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
        stage('Build Frontend') {
            steps {
                dir('edu360-frontend') {
                    sh '''
                        echo "⚙️ Installing Frontend Dependencies..."
			export CI=false
                        npm run build
                    '''
                }
            }
        }

        stage('Deploy Frontend to S3') {
    steps {
        dir('edu360-frontend') {
            withAWS(credentials: 'aws-edu360', region: "${AWS_DEFAULT_REGION}") {
                sh '''
                    echo "🚀 Deploying Frontend to S3..."
                    aws s3 sync build/ s3://${S3_BUCKET}/ --delete
                '''
            }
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
