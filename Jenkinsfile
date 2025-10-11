pipeline {
    agent any

    environment {
        // Path to the SSH key inside Jenkins container
        SSH_KEY = "/var/jenkins_home/.ssh/edu360.pem"
        EC2_USER = "ec2-user"
        EC2_HOST = "35.154.117.119"
        FRONTEND_BUCKET = "edu3601"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/charan-sai-ramisetti/edu360.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('edu360-backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Deploy Backend to EC2') {
            steps {
                sh """
                    scp -i ${SSH_KEY} -o StrictHostKeyChecking=no edu360-backend/target/*.jar ${EC2_USER}@${EC2_HOST}:/home/ec2-user/backend.jar
                    ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'pkill -f backend.jar || true'
                    ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'nohup java -jar /home/ec2-user/backend.jar > backend.log 2>&1 &'
                """
            }
        }

        stage('Build Frontend') {
            steps {
                dir('edu360-frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Deploy Frontend to S3') {
            steps {
                sh """
                    aws s3 sync edu360-frontend/build/ s3://${FRONTEND_BUCKET}/ --delete
                """
            }
        }
    }

    post {
        success {
            echo "Edu360 Deployment Successful ✅"
        }
        failure {
            echo "Deployment Failed ❌"
        }
    }
}
