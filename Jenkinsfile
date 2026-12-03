pipeline{
    agent any

    stages{
        stage("verification"){
            steps{
                sh '''
               
                 '''
            }
        }
        stage("helm deploy"){
            steps{
                sh 'helm upgrade --install javaspring $WORKSPACE'
            }
        }

    }
    post {
        always{
            emailext body: '''Hi,

     The jenkins has been failed . please check it.

     Thanks
     Devops Team''', subject: 'testing jenkins pipeline: $JOB_URL', to: 'malleshdevops2021@outlook.com'
        }
    }
}
