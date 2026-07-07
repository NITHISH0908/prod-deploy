
    pipeline{
        agent any
        stages{
            stage('Build'){
                steps{
                echo "Building the application"
                }
            }
            stage('sonar'){
                steps{
                echo "Building the sonar application"
                }
            }
            stage('DockerBuild'){
                steps{
                echo "Building the Docker file"
                }
            }
            stage('Dockerpush'){
                steps{
                echo "Pushing the docker image"
                }
            }
            stage('DeploytoDev'){
                steps{
                echo "deplying the application to Dev Env"
                }
            }
             stage('DeploytoTest'){
                steps{
                echo "deplying the application to Test Env"
                }
            }
             stage('Deploytostage'){
                 
                steps{
                echo "deplying the application to stage Env"
                }
            }
             stage('DeploytoProd'){
                input{
                    message "Ready to deplo in prod ?"
                    ok 'yes'
                    submitter 'Nithish0908'
                }
                
                steps{
                echo "deplying the application to roduction Env"
                }
            }
        }
    }
