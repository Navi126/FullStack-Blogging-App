pipeline {
    agent any
    parameters {
        string(name: 'ECR_REPO_NAME', defaultValue: 'blogging', description: 'Enter repository name')
        string(name: 'AWS_ACCOUNT_ID', defaultValue: '590161299170', description: 'Enter aws account ID')
        booleanParam(name: 'RUN_CLEANUP', defaultValue: 'false', description: 'Enter True or False')
        }
    tools {
        jdk 'JDK17'
        maven 'mymaven'
    }
    

    stages {
        stage('Git') {
            steps {
                git branch: 'main', url: 'https://github.com/Navi126/FullStack-Blogging-App.git'
            }
        }
        
        stage("SonarQube Analysis") {
            steps {
                withSonarQubeEnv('sonar-scanner') {
                    sh '''
                     mvn clean verify \
                     org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                     -Dsonar.projectKey=web
                     '''
                }
            }
        }
        stage ("Quality Gates") {
            steps {
                waitForQualityGate abortPipeline: false, credentialsId: 'Soanr-id'
            }
        }
        stage ("Compile") {
            steps {
                sh 'mvn compile'
            }
        }
        stage ("Test") {
            steps {
                sh 'mvn test'
            }
        }
        stage ("Build") {
            steps {
                sh 'mvn package'
            }
        }
        stage ("Trivy Scan fs .") {
            steps {
                sh "trivy fs . --format table -o trivy_fs.html"
            }
        }
        stage ("Artifact") {
            steps {
                nexusArtifactUploader artifacts: [[artifactId: 'twitter-app', classifier: '', file: 'target/twitter-app-0.0.3.jar', type: 'jar']], credentialsId: 'nexus-id', groupId: 'com.example', nexusUrl: '18.191.18.99:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'web', version: '0.0.3'
            }
        }
        
        stage ("Docker Build") {
            steps {
                sh"""
                pwd
                docker build -t ${params.ECR_REPO_NAME} .
                """
            }
        }
        
        stage ("Creating ECR repo") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                    sh """
                    aws configure set aws_access_key_id $AWS_ACCESS_KEY
                    aws configure set aws_secret_access_key $AWS_SECRET_KEY
                    aws ecr describe-repositories --repository-names ${params.ECR_REPO_NAME} --region us-east-2 || \
                    aws ecr create-repository --repository-name ${params.ECR_REPO_NAME} --region us-east-2
                    
                    """
                }
            }
        }
        stage ("Login to ECR ") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                    sh """
                    aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com
                    """
                }
            }
        }
        stage ("Tag Image") {
            steps {
                sh """
                docker tag ${params.ECR_REPO_NAME}:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:${BUILD_NUMBER}
                docker tag ${params.ECR_REPO_NAME}:latest ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:latest
                """
            }
        }
        stage ("Trivy Image Scan") {
            steps {
                sh """
                trivy image ${params.ECR_REPO_NAME}:latest
                """
            }
        }
        stage ("Image push to ECR") {
            steps {
                withCredentials([string(credentialsId: 'AWS_ACCESS_KEY', variable: 'AWS_ACCESS_KEY'), string(credentialsId: 'AWS_SECRET_KEY', variable: 'AWS_SECRET_KEY')]) {
                sh """
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:${BUILD_NUMBER}
                docker push ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:latest
                """
                }
            }
        }
        
        stage ("Docker images cleanup on Jenkins server") {
            steps {
                sh """
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:${BUILD_NUMBER}
                docker rmi ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:latest
                """
            }
        }
        
        stage ("Docker pull from ECR") {
            steps {
                sh """
                docker pull ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:latest
                """
                
            }
        }
        stage ("Clearing containers if already exists") {
            when { 
                expression { params.RUN_CLEANUP }
                }
            steps {
                
                sh """
                docker ps -f name=${params.ECR_REPO_NAME}-container -q |xargs --no-run-if-empty docker container stop
                docker rm ${params.ECR_REPO_NAME}-container
                """
            }
        }
        stage ("Deploying this latest images") {
            steps {
                sh """
                docker run -d --name ${params.ECR_REPO_NAME}-container -p 3001:8080 ${params.AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${params.ECR_REPO_NAME}:latest
                """
            }
        }
    }
  post {
        success {
            mail(
                to: 'naveenkandregula50@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2>Application Deployed Successfully!</h2>
                    <p>Project: ${env.JOB_NAME}</p>
                    <p>Build Number: ${env.BUILD_NUMBER}</p>
                    <p>Status: SUCCESS</p>
                    <p>Build URL: <a href="${env.BUILD_URL}">View Build</a></p>
                    <p>Application URL:
                    <a href="http://${env.APP_IP}:3000">Open Application</a></p>
                """
            )
        }

        failure {
            mail(
                to: 'naveenkandregula50@gmail.com',
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    Build Failed!
                    Project: ${env.JOB_NAME}
                    Build Number: ${env.BUILD_NUMBER}
                    Build URL: ${env.BUILD_URL}
                """
            )
        }
    }
}
