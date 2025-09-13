pipeline {
  agent any
  stages {
    stage('Install Backend') {
      steps {
        dir('backend') {
          sh 'npm install'
        }
      }
    }
    stage('Install Frontend') {
      steps {
        dir('frontend') {
          sh 'npm install'
          sh 'npm run build'
        }
      }
    }
  }
}
