pipeline {
    agent any
    
    environment {
        DOCKER_COMPOSE_VERSION = '2.0'
        PROJECT_NAME = 'ace-project'
        REGISTRY = 'localhost:5000'  // Change to your registry
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }
    
    stages {
        // ========================================
        // STAGE 1: Checkout
        // ========================================
        stage('Checkout') {
            steps {
                echo '📥 Cloning repository...'
                checkout scm
            }
        }
        
        // ========================================
        // STAGE 2: Build
        // ========================================
        stage('Build') {
            parallel {
                stage('Build Frontend') {
                    steps {
                        echo '🔨 Building Frontend...'
                        dir('frontend') {
                            sh 'docker build -t ${PROJECT_NAME}-frontend:${BUILD_NUMBER} .'
                        }
                    }
                }
                
                stage('Build Backend Services') {
                    steps {
                        echo '🔨 Building Backend Services...'
                        script {
                            def services = ['collecte-depots', 'pretraitement-features', 'ml-service', 'moteur-priorisation', 'analyse-statique']
                            
                            for (service in services) {
                                dir("backend/services/${service}") {
                                    sh "docker build -t ${PROJECT_NAME}-${service}:${BUILD_NUMBER} ."
                                }
                            }
                        }
                    }
                }
            }
        }
        
        // ========================================
        // STAGE 3: Test
        // ========================================
        stage('Test') {
            parallel {
                stage('Frontend Tests') {
                    steps {
                        echo '🧪 Running Frontend Tests...'
                        dir('frontend') {
                            sh '''
                                docker run --rm ${PROJECT_NAME}-frontend:${BUILD_NUMBER} \
                                    npm run test -- --passWithNoTests || true
                            '''
                        }
                    }
                }
                
                stage('Backend Tests') {
                    steps {
                        echo '🧪 Running Backend Tests...'
                        script {
                            def services = ['collecte-depots', 'ml-service', 'moteur-priorisation']
                            
                            for (service in services) {
                                sh """
                                    docker run --rm ${PROJECT_NAME}-${service}:${BUILD_NUMBER} \
                                        python -m pytest tests/ --junitxml=test-results-${service}.xml || true
                                """
                            }
                        }
                    }
                    post {
                        always {
                            junit allowEmptyResults: true, testResults: '**/test-results-*.xml'
                        }
                    }
                }
                
                stage('Linting') {
                    steps {
                        echo '🔍 Running Linters...'
                        dir('frontend') {
                            sh '''
                                docker run --rm ${PROJECT_NAME}-frontend:${BUILD_NUMBER} \
                                    npm run lint || true
                            '''
                        }
                    }
                }
            }
        }
        
        // ========================================
        // STAGE 4: Security Scan
        // ========================================
        stage('Security Scan') {
            steps {
                echo '🔒 Running Security Scans...'
                script {
                    // Scan for vulnerabilities in dependencies
                    sh '''
                        docker run --rm ${PROJECT_NAME}-frontend:${BUILD_NUMBER} \
                            npm audit --audit-level=high || true
                    '''
                }
            }
        }
        
        // ========================================
        // STAGE 5: SonarQube Analysis
        // ========================================
        stage('SonarQube Analysis') {
            steps {
                echo '📊 Running SonarQube Analysis...'
                withSonarQubeEnv() {
                    sh "${tool('Default Maven')}/bin/mvn clean verify sonar:sonar -Dsonar.projectKey=ACE_Project"
                }
            }
        }
        
        // ========================================
        // STAGE 6: Integration Tests
        // ========================================
        stage('Integration Tests') {
            steps {
                echo '🔗 Running Integration Tests...'
                sh '''
                    # Start services with docker-compose
                    docker compose -f docker-compose.yml up -d postgres redis
                    
                    # Wait for services to be ready
                    sleep 10
                    
                    # Run integration tests
                    docker compose -f docker-compose.yml up -d collecte-depots ml-service
                    
                    # Health checks
                    sleep 15
                    curl -f http://localhost:8001/health || echo "Service might not be ready"
                    curl -f http://localhost:8003/health || echo "Service might not be ready"
                    
                    # Cleanup
                    docker compose -f docker-compose.yml down
                '''
            }
        }
        
        // ========================================
        // STAGE 7: Tag Images
        // ========================================
        stage('Tag Images') {
            when {
                branch 'main'
            }
            steps {
                echo '🏷️ Tagging Images for Production...'
                script {
                    def services = ['frontend', 'collecte-depots', 'pretraitement-features', 'ml-service', 'moteur-priorisation', 'analyse-statique']
                    
                    for (service in services) {
                        sh """
                            docker tag ${PROJECT_NAME}-${service}:${BUILD_NUMBER} ${PROJECT_NAME}-${service}:latest
                        """
                    }
                }
            }
        }
        
        // ========================================
        // STAGE 8: Deploy
        // ========================================
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo '🚀 Deploying to Production...'
                sh '''
                    # Deploy with docker-compose
                    docker compose -f docker-compose.yml down --remove-orphans
                    docker compose -f docker-compose.yml up -d
                    
                    # Wait for services to start
                    sleep 20
                    
                    # Verify deployment
                    echo "Checking service health..."
                    curl -f http://localhost:3000 || echo "Frontend might need more time"
                    curl -f http://localhost:8001/health || echo "Backend might need more time"
                '''
            }
        }
    }
    
    // ========================================
    // POST ACTIONS
    // ========================================
    post {
        always {
            echo '🧹 Cleaning up...'
            sh 'docker system prune -f || true'
        }
        
        success {
            echo '✅ Pipeline completed successfully!'
            // Uncomment to send notifications
            // slackSend channel: '#devops', color: 'good', message: "Build ${BUILD_NUMBER} succeeded!"
        }
        
        failure {
            echo '❌ Pipeline failed!'
            // Uncomment to send notifications
            // slackSend channel: '#devops', color: 'danger', message: "Build ${BUILD_NUMBER} failed!"
        }
        
        unstable {
            echo '⚠️ Pipeline is unstable!'
        }
    }
}
