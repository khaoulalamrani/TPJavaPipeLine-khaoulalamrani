pipeline {
    agent {
        docker {
            // Image contenant Maven et Git
            image 'my-maven-git:latest'
            // Pour réutiliser le cache Maven local entre builds
            args '-v $HOME/.m2:/root/.m2'
        }
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo '=== Stage Checkout démarré ==='
                // Nettoyer le répertoire
                sh "rm -rf *"
                // Cloner le repository Git
                sh "git clone https://github.com/simoks/java-maven.git"
                echo '=== Stage Checkout terminé ==='
            }
        }
        
        stage('Build') {
            steps {
                echo '=== Stage Build démarré ==='
                script {
                    def currentDir = pwd()
                    echo "Répertoire courant: ${currentDir}"
                    
                    // Naviguer vers le répertoire contenant le projet Maven
                    dir('java-maven/maven') {
                        echo '=== Nettoyage et compilation Maven ==='
                        sh 'mvn clean test package'
                        
                        echo '=== Exécution de l application ==='
                        sh "java -jar target/maven-0.0.1-SNAPSHOT.jar"
                    }
                }
                echo '=== Stage Build terminé ==='
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline exécuté avec succès!'
        }
        failure {
            echo '❌ Le pipeline a échoué.'
        }
    }
}