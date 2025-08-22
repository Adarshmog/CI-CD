pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        SONAR_TOKEN = credentials('sonarqube')
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/Adarshmog/CI-CD.git', branch: 'main'
            }
        }

        stage('Build WAR with Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh 'mvn sonar:sonar -Dsonar.projectKey=devops_git'
                }
            }
        }

        stage('Check Quality Gate') {
            steps {
                sh '''
                curl -s -u $SONAR_TOKEN: \
                'http://localhost:9000/api/qualitygates/project_status?projectKey=devops_login' \
                | grep -q '"status":"ERROR"' && echo 'Quality Gate FAILED' && exit 1 || echo 'Quality Gate PASSED'
                '''
            }
        }

        stage('Deploy with Ansible') {
            steps {
                dir('Ansible') {
                    withCredentials([string(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS')]) {
                        sh '''
                        # Create a temporary vault password file
                        echo "$VAULT_PASS" > vault_pass.txt

                        # Run ansible-playbook with the vault password file
                        ansible-playbook -i inventory playbook.yml --vault-password-file vault_pass.txt

                        # Cleanup
                        rm -f vault_pass.txt
                        '''
                    }
                }
            }
        }
    }
}

