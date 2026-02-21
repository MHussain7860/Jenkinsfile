pipeline {
    agent any

    tools {
        maven 'maven3.9.9'
    }

    

    stages {

        stage('Checkout') {
            steps {
                echo "Cloning Repository..."
                git branch: 'feature',
                    url: 'https://github.com/KandlaguntaVenkataSivaNiranjanReddy/spring-boot-mongo-docker-kkfunda.git'
            }
        }

        stage('Maven Build') {
            steps {
                echo "Building the Maven Project..."
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    echo "Running SonarQube analysis..."
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.projectKey=spring-boot-mongo \
                        -Dsonar.projectName="Spring Boot Mongo Project"
                    '''
                }
            }
        }

        stage('Build & Tag Docker Image') {
    steps {
        script {
            echo "Building Docker image..."
            withDockerRegistry(credentialsId: 'docker') {
                sh 'docker build -t niranjanreddy1231/mongospring:latest .'
            }
        }
    }
}

stage('Trivy Image Scan') {
    steps {
        echo "Scanning Docker image for vulnerabilities using Trivy..."
        sh '''
            trivy image --exit-code 0 --severity HIGH,CRITICAL niranjanreddy1231/mongospring:latest
            trivy image --exit-code 1 --severity CRITICAL niranjanreddy1231/mongospring:latest || true
        '''
    }
}

stage('Push Docker Image') {
    steps {
        script {
            echo "Pushing Docker image to DockerHub..."
            withDockerRegistry(credentialsId: 'docker') {
                
                sh 'docker tag niranjanreddy1231/mongospring:latest malikhussain/mongospring:v2 '
                sh 'docker push malikhussain/mongospring:v2'
            }
        }
    }
}
stage('Deploy to Kubernetes') {
            steps {
                echo "Deploying application to Kubernetes..."
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl apply -f springappmongo.yaml
                        
                        
                    '''
                }
            }
        }


        
    
    }
}

##########################################################

above Jenkins file is working perfectly
##########################################################
