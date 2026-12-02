pipeline {
  agent any
  environment {
    SITE_URL = 'http://16.112.17.99/'
  }
  stages {
    stage('Info') {
      steps {
        echo "Branch: ${env.BRANCH_NAME}, Build: ${env.BUILD_NUMBER}"
        sh 'ls -l'
      }
    }
    stage('Update page') {
      steps {
        sh '''
          set -e
          sed -i "s|__BRANCH__|$BRANCH_NAME|; s|__BUILD__|$BUILD_NUMBER|; s|__DATE__|$(date '+%d %b %Y %H:%M')|" index.html
          grep -E "Branch:|Build #" index.html
        '''
      }
    }
    stage('Test') {
      steps {
        sh '''
          set -e
          grep -q "<h1>" index.html
          echo "HTML check passed"
        '''
      }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps {
        sh '''
          set -e
          cat index.html | sudo /usr/bin/tee /var/www/html/index.html > /dev/null
          sudo /usr/bin/chmod 644 /var/www/html/index.html
        '''
      }
    }
    stage('Verify') {
      when { branch 'main' }
      steps {
        sh 'curl -sf --max-time 10 http://localhost/ | grep "Build #$BUILD_NUMBER"'
      }
    }
  }
  post {
    success { echo "Success on branch ${env.BRANCH_NAME}" }
    failure { echo "Failed on branch ${env.BRANCH_NAME}, check the console output" }
  }
}
