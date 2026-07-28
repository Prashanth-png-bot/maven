pipeline
{ 
    agent any
    stages
    {
        stage('continuousdownload')
        {
        steps
            {
                git 'https://github.com/Prashanth-png-bot/maven.git'
            }
        }
        stage('continuousbuild')
        {
            steps
            {
                sh 'mvn package'
            }
        }
         stage('continuousdeployment')
        {
            steps
            {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '128aa12b-8ed2-4462-a0c8-b987388278ca', path: '', url: 'http://172.31.31.209:8080')], contextPath: 'testapp', war: '**/*.war'
            }
        }
        stage('continuoustesting')
        {
            steps
            {
                git 'https://github.com/Prashanth-png-bot/functionaltesting.git'
                sh 'java -jar /var/lib/jenkins/workspace/Declarativepipeline/testing.jar'
            }
        }
        stage('continuousdeliver')
        {
            steps
            {
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '128aa12b-8ed2-4462-a0c8-b987388278ca', path: '', url: 'http://172.31.30.148:8080')], contextPath: 'prodapp', war: '**/*.war'
            }
        }
    }
}
