pipeline{
    agent any
    stages{
        stage("git checkout"){
            steps{
                git credentialsId: 'prasanta', url: 'https://github.com/kprasantasg87/JENKINS_CLASS'
            }
        }
        stage("script sxecution"){
            steps{
                echo "testing"
                sh 'sh test.sh'
            }
        }
    }
}
