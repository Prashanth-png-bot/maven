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
                deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '949cb094-d62f-4a09-add6-4ee531d69098', path: '', url: 'http://172.31.23.4:8080')], contextPath: 'testapp', war: '**/*.war'
            }
        }
        stage('continuoustesting')
        {
            steps
            {
                git 'https://github.com/Prashanth-png-bot/functionaltesting.git'
                sh 'java -jar /var/lib/jenkins/workspace/Declarativepipeline1/testing.jar'
            }
        }
        stage('continuousdeliver')
        {
            steps
            {
              deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '949cb094-d62f-4a09-add6-4ee531d69098', path: '', url: 'http://172.31.23.4:8080')], contextPath: 'test', war: '**/*.war'
            }
        }
    }
}
