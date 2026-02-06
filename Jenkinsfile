pipeline {
  agent any 
  stages {
    stage ('Checkout') {
      steps { 
        checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/Bibek-2024/home-lab-cicd-demo.git']])
        echo "Checkoutdone"
      }
    }
    stage ('Build') {
      steps {
        script {
          sh "docker build -t bibekdec2022/dev ."
        }
      }
    }
    stage ('Push Image to Dockerhub') {
      steps {  
        script {
	         sh "docker login -u bibekdec2022 -p $DOCKERPASS"
           sh "docker push bibekdec2022/dev"
        } 
      }
    }
    stage('Deploying Flask container to Kubernetes') {
      steps {
        withKubeConfig(credentialsId: 'newk8s', serverUrl: 'https://192.168.49.2:8443') {
          sh 'kubectl apply -f deployment.yaml'
          sh 'kubectl apply -f service.yaml'
        } 
      }
    }
 } 
}
