pipeline {
    agent any

    environment {
        DOCKER_ID  = 'keriboul'      // à remplacer
        DOCKER_TAG = "v.${BUILD_NUMBER}"
    }

    options {
        disableConcurrentBuilds()   // les tests utilisent les ports fixes 8001/8002/8080
    }

    stages {

        stage('Build images') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Test') {
            steps {
                sh '''
                docker compose up -d

                wait_for() {
                  for i in $(seq 1 20); do
                    if curl -sf "$1" > /dev/null; then echo "OK: $1"; return 0; fi
                    echo "En attente de $1 ($i/20)"; sleep 3
                  done
                  echo "TIMEOUT: $1"; return 1
                }

                wait_for http://localhost:8001/api/v1/movies/docs
                wait_for http://localhost:8002/api/v1/casts/docs
                wait_for http://localhost:8080/api/v1/movies/docs
                wait_for http://localhost:8080/api/v1/casts/docs

                # Test fonctionnel : créer un cast puis un film qui le référence
                curl -sf -X POST http://localhost:8002/api/v1/casts/ \
                     -H 'Content-Type: application/json' \
                     -d '{"name":"Test Actor","nationality":"FR"}'
                curl -sf -X POST http://localhost:8001/api/v1/movies/ \
                     -H 'Content-Type: application/json' \
                     -d '{"name":"Test Movie","plot":"Plot","genres":["drama"],"casts_id":[1]}'
                curl -sf http://localhost:8080/api/v1/movies/ | grep -q "Test Movie"
                '''
            }
            post {
                failure {
                    sh 'docker compose logs --tail=50 || true'
                }
                always {
                    sh 'docker compose down -v || true'
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                    echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                    docker push $DOCKER_ID/movie-service:$DOCKER_TAG
                    docker push $DOCKER_ID/cast-service:$DOCKER_TAG
                    '''
                }
            }
            post {
                always { sh 'docker logout || true' }
            }
        }

        stage('Deploy dev')     { steps { deployTo('dev',     30001, 30011, 1) } }
        stage('Deploy qa')      { steps { deployTo('qa',      30002, 30012, 1) } }
        stage('Deploy staging') { steps { deployTo('staging', 30003, 30013, 1) } }

        stage('Deploy prod') {
            when { expression { env.GIT_BRANCH == 'origin/master' || env.GIT_BRANCH == 'master' } }
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: 'Valider le déploiement en PRODUCTION ?', ok: 'Déployer'
                }
                deployTo('prod', 30004, 30014, 2)
            }
        }
    }
}

def deployTo(String ns, int moviePort, int castPort, int replicas) {
    withCredentials([file(credentialsId: 'config', variable: 'KUBECONFIG')]) {
        sh """
        helm upgrade --install cast ./charts \\
          --namespace ${ns} --create-namespace \\
          -f charts/values-cast.yaml \\
          --set image.repository=${env.DOCKER_ID}/cast-service \\
          --set image.tag=${env.DOCKER_TAG} \\
          --set service.nodePort=${castPort} \\
          --set replicaCount=${replicas} \\
          --wait --timeout 3m

        helm upgrade --install movie ./charts \\
          --namespace ${ns} \\
          -f charts/values-movie.yaml \\
          --set image.repository=${env.DOCKER_ID}/movie-service \\
          --set image.tag=${env.DOCKER_TAG} \\
          --set service.nodePort=${moviePort} \\
          --set replicaCount=${replicas} \\
          --wait --timeout 3m
        """
    }
}
