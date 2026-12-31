pipeline {
    agent { label 'linux && rocky9 && x86_64' }

    environment {
        APP = 'bin/app'
    }

    stages {
        stage('Build') {
            steps {
                sh '''
                    go version
                    go build -o "$APP" .
                '''
            }
        }

        stage('Test de la sortie') {
            steps {
                sh '''
                    set -eu
                    output=$("./$APP")
                    echo "Sortie : $output"

                    if [ -z "$output" ]; then
                        echo "ERREUR : la commande n'a rien renvoyé"
                        exit 1
                    fi
                '''
            }
        }
    }
}