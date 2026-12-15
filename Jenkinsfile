
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        REGISTRY_CONTAINER = "local-registry"
        PYTHON = "C:\\Users\\student\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '''
                    echo Checking Python...
                    "%PYTHON%" --version

                    echo Checking Docker...
                    docker --version
                    docker info
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                    echo Building Docker image...

                    docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .

                    if errorlevel 1 exit /b 1

                    echo Docker image built successfully!
                '''
            }
        }

        stage('4. Start Docker Registry') {
            steps {
                bat '''
                    echo Checking Docker Registry...

                    docker container inspect %REGISTRY_CONTAINER% >nul 2>&1

                    if errorlevel 1 (
                        echo Registry does not exist. Creating registry...
                        docker run -d -p 5000:5000 --restart=always --name %REGISTRY_CONTAINER% registry:2
                    ) else (
                        echo Registry already exists. Starting it...
                        docker start %REGISTRY_CONTAINER%
                    )

                    if errorlevel 1 exit /b 1

                    echo Waiting for registry...

                    powershell -NoProfile -Command "$ready=$false; for($i=0; $i -lt 30; $i++) { try { Invoke-RestMethod -Uri 'http://localhost:5000/v2/' -TimeoutSec 2 | Out-Null; $ready=$true; break } catch { Start-Sleep -Seconds 2 } }; if(-not $ready) { Write-Error 'Registry is not responding'; exit 1 }"

                    if errorlevel 1 exit /b 1

                    echo Docker Registry is ready!
                '''
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat '''
                    echo Pushing Docker image...

                    docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    echo Image pushed successfully!
                '''
            }
        }

        stage('6. Verify Image') {
            steps {
                bat '''
                    echo Checking pushed image...

                    docker pull %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    echo Image verification successful!
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS! Docker image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} was pushed and verified."
        }

        failure {
            echo "FAILED! Check Jenkins Console Output for the error."
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
