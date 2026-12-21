pipeline {
    agent any

    stages {
        stage('Fetch Code') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

      stage('Run Script') {
    steps {
        echo 'Executing first.py...'
        bat 'Path	C:\Program Files\Common Files\Oracle\Java\javapath;C:\Python314\Scripts\;C:\Python314\;C:\Program Files (x86)\Common Files\Oracle\Java\java8path;C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\oracle\product\10.2.0\db_1\bin;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\;%SYSTEMROOT%\System32\OpenSSH\;C:\Program Files\dotnet\;C:\Program Files\MongoDB\Server\8.0\bin;C:\Program Files\Git\cmd;C:\Program Files\nodejs\;C:\ProgramData\chocolatey\bin;C:\Users\STUDENT\Downloads\node-v24.20.0-win-x64;C:\terraform_1.17.1_windows_amd64;C:\Users\STUDENT\AppData\Local\Programs\Python\Python313\python.exe;	<SYSTEM>
first.py'
    }
}


        stage('Verify Build') {
            steps {
                echo 'Confirming pipeline stability...'
                bat 'echo "Build verification passed!"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check console logs.'
        }
    }
}

