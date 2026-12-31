pipeline {
    agent any
    environment {
        BUILD_VERSION = VersionNumber (versionNumberString: '${BUILD_YEAR}.${BUILD_MONTH}.${BUILDS_THIS_MONTH}')
        IMAGE_NAME = "utm-builder"
        PROJECT_NAME = "utm-builder"
        IMAGE_TAG_DEV = "dev-latest"
    }
    options { buildDiscarder(logRotator(numToKeepStr: '10')) } // keeping only X number of builds
    stages {
        // stage('Build DEV for GHCR') {
        //     environment {
        //         GHCR_CREDS = credentials('ghcr-creds')
        //         GHCR_REPO = "ghcr.io/homelabtales"
        //     }
        //     when {
        //         branch "dev"
        //     }
        //     steps {
        //         echo "Building DEV Docker image for GHCR ..."
        //         sh "docker build -t $GHCR_REPO/$IMAGE_NAME:$IMAGE_TAG_DEV ."
        //         // Next line in single quotes for security
        //         sh 'echo $GHCR_CREDS_PSW | docker login -u $GHCR_CREDS_USR --password-stdin $GHCR_REPO'
        //         sh "docker push $GHCR_REPO/$IMAGE_NAME:$IMAGE_TAG_DEV"
        //     }
        // }
        // stage('Deploy DEV on HOMELAB (Host)') {
        //     environment {
        //         MONGO_CREDS = credentials('creds-mongo-utm-builder') // fetches a set of credentials based on the identifier
        //         MONGO_ADMIN_USER = "$MONGO_CREDS_USR" // uses above creds. essential for bringing the variables to jenkins container
        //         MONGO_ADMIN_PASS = "$MONGO_CREDS_PSW" // uses above creds. essential for bringing the variables to jenkins container
        //     }
        //     when {
        //         branch "dev" 
        //     }
        //     steps {
        //         sh "docker image prune --all --force"
        //         // sh "printenv"
        //         sh "curl -o compose.base.yaml https://raw.githubusercontent.com/juronja/utm-builder/refs/heads/dev/compose.base.yaml > compose.base.yaml"
        //         sh "curl -o compose.yaml https://raw.githubusercontent.com/juronja/utm-builder/refs/heads/dev/compose.dev.yaml > compose.yaml"
        //         echo "Starting container $PROJECT_NAME ..."
        //         sh "docker compose up -d --remove-orphans"
        //     }
        // }
        stage('Build MAIN for Dockerhub') {
            environment {
                DOCKERHUB_CREDS = credentials('dockerhub-creds')
                DOCKERH_REPO = "juronja"
            }
            when {
                branch "main" 
            }
            steps {
                echo "Building Docker image for Docker Hub ..."
                sh "docker build -t $DOCKERH_REPO/$IMAGE_NAME:latest -t $DOCKERH_REPO/$IMAGE_NAME:$BUILD_VERSION ."
                // Next line in single quotes for security
                sh 'echo $DOCKERHUB_CREDS_PSW | docker login -u $DOCKERHUB_CREDS_USR --password-stdin'
                sh "docker push $DOCKERH_REPO/$IMAGE_NAME:latest"
                sh "docker push $DOCKERH_REPO/$IMAGE_NAME:$BUILD_VERSION"
            }
        }
        stage('Deploy MAIN on HOSTING-PROD') {
            when {
                branch "main" 
            }
            steps {
                script {
                    echo "Deploying Docker container on HOSTING-PROD ..."
                    
                    def remote = [:]
                    remote.name = "hosting-prod"
                    remote.host = "hosting-prod.lan"
                    remote.allowAnyHosts = true

                    withCredentials([sshUserPrivateKey(credentialsId: 'ssh-hosting-prod', keyFileVariable: 'keyfile', usernameVariable: 'user')]) {
                        remote.user = user
                        remote.identityFile = keyfile

                        sshScript remote: remote, script: "compose-commands.sh"
                    }
                }
            }
        }
    }
}