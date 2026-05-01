pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sshagent(['ssh-key-dmin']) {
                    bat '''
                    scp target/Devops-Program8-0.0.1-SNAPSHOT.jar dmin@192.168.217.59:/home/dmin/deployment/
                    ssh dmin@192.168.217.59 "ansible-playbook /home/dmin/deploy.yml"
                    '''
                }
            }
        }
    }
}
