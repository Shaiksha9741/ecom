//#!groovy

//node {

    //try {
        //stage 'Checkout'
            checkout scm

            //sh 'git log HEAD^..HEAD --pretty="%h %an - %s" > GIT_CHANGES'
            //def lastChanges = readFile('GIT_CHANGES')
           // slackSend color: "warning", message: "Started `${env.JOB_NAME}#${env.BUILD_NUMBER}`\n\n_The changes:_\n${lastChanges}"

        // stage 'Test'
        //     // sh 'virtualenv env -p python3.10'
        //     // sh '. env/bin/activate'
        //     // sh 'env/bin/pip install -r requirements.txt'
        //     sh 'env/bin/python3.10 manage.py test --testrunner=blog.tests.test_runners.NoDbTestRunner'

        //stage 'Deploy'
               //sh './Deployments/deploy_prod.sh'
//sshagent(['ec2-ssh-key']) 
    //ssh -o StrictHostKeyChecking=no ubuntu@ec2-13.233.53.199.ap-south-1.compute.amazonaws.com <<EOF
      //cd myecommerce
      //git pull
      //source env/bin/activate
      //./manage.py migrate
      //sudo systemctl restart nginx
      //sudo systemctl restart gunicorn
    //EOF
    //'''
//}//

        //stage 'Publish results'
            //slackSend color: "good", message: "Build successful: `${env.JOB_NAME}#${env.BUILD_NUMBER}` <${env.BUILD_URL}|Open in Jenkins>"
    //}//

    //catch (err) {
        //slackSend color: "danger", message: "Build failed :face_with_head_bandage: \n`${env.JOB_NAME}#${env.BUILD_NUMBER}` <${env.BUILD_URL}|Open in Jenkins>"

        //throw err
   // }//

//}//

pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Shaiksha9741/ecom.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 --version
                    pip3 --version
                    pip3 install -r requirements.txt
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Django application'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 manage.py check'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
