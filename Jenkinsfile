pipeline {
  agent any

  environment{
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "abh-app"

    stages{
      stage("1.Checkout Code"){
        steps{
          checkout scm
        }
      }
      stage("2.Build and test){
            steps{
              bat 'C:\\Users\\DELL\\AppData\\Local\\Programs\\Python\\Python315\\python.exe'
            }
            }
      stage("3.build and tag images"){
        steps{
          bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:{BUILD_NUMBER} ."
        }
      }
    steps("4.push image to registry"){
      steps{
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:{BUILD_NUMBER}"
      }
    }
            }
    post{
      success{
        echo'successfull'
      }
    }
            }
              
