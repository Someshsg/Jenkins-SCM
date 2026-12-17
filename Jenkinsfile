pipeline {
   agent any
 
   stages {
 
       stage('Build') {
           steps {
               echo 'Building application Version2.....'
           }
       }
 
       stage('Test') {
           steps {
               echo 'Running test cases...'
           }
       }
 
       stage('Deploy') {
           steps {
               echo 'Deploying application...'
           }
       }
   }
 
   post {
       success {
           echo 'Pipeline completed successfully!'
       }
 
       failure {
           echo 'Pipeline failed!'
       }
   }
}
