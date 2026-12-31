pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'docker build -t flaskapp:v${BUILD_NUMBER} .' }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f api || true'
        sh 'docker run -d --name api -p 5001:5000 flaskapp:v${BUILD_NUMBER}'
      }
    }
    stage('Test') {
      steps { sh 'sleep 3; curl -f http://localhost:5001 | grep "hello from Anjan love you"' }
    }
  }
}
