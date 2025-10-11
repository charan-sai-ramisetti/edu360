pipeline {
    agent any

    environment {
        SSH_KEY = "/var/jenkins_home/.ssh/edu360.pem"
        EC2_USER = "ec2-user"
        EC2_HOST = "35.154.117.119"
        FRONTEND_BUCKET = "edu3601"
        AWS_DEFAULT_REGION = "ap-south-1"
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
                script {
                    try {
                        sh """
                            echo "🚀 Deploying Backend to EC2..."
                            scp -i ${SSH_KEY} -o StrictHostKeyChecking=no edu360-backend/target/*.jar ${EC2_USER}@${EC2_HOST}:/home/ec2-user/backend.jar
                            ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'pkill -f backend.jar || true'
                            ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'nohup java -jar /home/ec2-user/backend.jar > backend.log 2>&1 &'
                        """
                    } catch (err) {
                        echo "⚠️ Backend deployment failed but continuing: ${err}"
                    }
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('edu360-frontend') {
                    sh '''
                        echo "⚙️ Installing Frontend Dependencies..."
                        npm cache clean --force
                        npm install --legacy-peer-deps --network-concurrency=1
                        npm run build
                    '''
                }
            }
        }

        stage('Deploy Frontend to S3') {
            steps {
                withAWS(credentials: 'aws-edu360', region: "${AWS_DEFAULT_REGION}") {
                    sh """
                        echo "🚀 Deploying Frontend to S3..."
                        aws s3 sync edu360-frontend/build/ s3://${FRONTEND_BUCKET}/ --delete
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ Edu360 Deployment Successful!"
        }
        failure {
            echo "❌ Deployment Failed!"
        }
    }
}
