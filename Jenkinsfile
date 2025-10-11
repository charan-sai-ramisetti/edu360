pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'  // change if different
        S3_BUCKET = 'edu3601'
        EC2_USER = 'ec2-user'
        EC2_HOST = '35.154.117.119'
        PEM_KEY = '/var/jenkins_home/.ssh/edu360.pem'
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
                sh '''
                    echo "🚀 Deploying Backend to EC2..."
                    scp -i ${PEM_KEY} -o StrictHostKeyChecking=no edu360-backend/target/Edu360-0.0.1-SNAPSHOT.jar ${EC2_USER}@${EC2_HOST}:/home/ec2-user/backend.jar
                    ssh -i ${PEM_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} "pkill -f backend.jar || true"
                    ssh -i ${PEM_KEY} -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} "nohup java -jar /home/ec2-user/backend.jar > /home/ec2-user/backend.log 2>&1 &"
                '''
            }
        }

        stage('Build Frontend') {
            steps {
                dir('edu360-frontend') {
                    sh '''
                        echo "⚙️ Installing Frontend Dependencies..."
                        rm -rf node_modules package-lock.json || true
                        npm cache clean --force
                        npm install --legacy-peer-deps --fetch-timeout=60000

                        npm run build
                    '''
                }
            }
        }

        stage('Deploy Frontend to S3') {
            steps {
                dir('edu360-frontend') {
                    sh '''
                        echo "🚀 Deploying Frontend to S3..."
                        aws s3 sync build/ s3://${S3_BUCKET}/ --delete
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ Deployment Successful!"
        }
        failure {
            echo "❌ Deployment Failed!"
        }
    }
}
