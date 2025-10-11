pipeline {
    agent any

    environment {
        // AWS and EC2 Config
        AWS_DEFAULT_REGION = 'ap-south-1'
        FRONTEND_BUCKET = 'edu3601'
        EC2_USER = 'ec2-user'
        EC2_HOST = '35.154.117.119'
        SSH_KEY = '/var/jenkins_home/.ssh/edu360.pem'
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
                    sh '''
                        echo "⚙️ Building Backend..."
                        mvn clean package -DskipTests
                    '''
                }
            }
        }

        stage('Deploy Backend to EC2') {
            steps {
                sh """
                    echo "🚀 Deploying Backend to EC2..."
                    scp -i ${SSH_KEY} -o StrictHostKeyChecking=no edu360-backend/target/*.jar ${EC2_USER}@${EC2_HOST}:/home/ec2-user/backend.jar
                    ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'pkill -f backend.jar || true'
                    ssh -i ${SSH_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} 'nohup java -jar /home/ec2-user/backend.jar > backend.log 2>&1 &'
                """
            }
        }

        stage('Build Frontend') {
            steps {
                dir('edu360-frontend') {
                    sh '''
                        echo "⚙️ Building Frontend..."
                        export CI=false
                        # Clear npm cache
                        npm cache clean --force
                        # Increase npm sockets to avoid network issues
                        npm set maxsockets 15
                        # Install dependencies with retry
                        n=0
                        until [ $n -ge 3 ]
                        do
                           npm install --legacy-peer-deps && break
                           n=$((n+1))
                           echo "⚠️ npm install failed, retrying ($n/3)..."
                           sleep 5
                        done
                        # Build project with retry
                        n=0
                        until [ $n -ge 3 ]
                        do
                           npm run build && break
                           n=$((n+1))
                           echo "⚠️ npm run build failed, retrying ($n/3)..."
                           sleep 5
                        done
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
