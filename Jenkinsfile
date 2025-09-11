pipeline {
agent any
stages {
stage('Checkout') {
steps {
git branch: 'main', url: ' https://github.com/quan-le/8.2CDevSecOps.git'
}
}
stage('Install Dependencies') {
steps {
sh 'npm install'
}
}
stage('Run Tests') {
steps {
sh 'npm test || true' // Allows pipeline to continue despite test failures
}
}
stage('Generate Coverage Report') {
steps {
// Ensure coverage report exists
sh 'npm run coverage || true'
}
}
stage('NPM Audit (Security Scan)') {
steps {
sh 'npm audit || true' // This will show known CVEs in the output
}
}
stage('SonarCloud Analysis') {
    steps {
        sh 
        '''
        # Download SonarScanner CLI (Linux example)
        curl -Lo sonar-scanner-cli.zip https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-5.14.0.36054-linux.zip
        unzip sonar-scanner-cli.zip
        chmod +x sonar-scanner-5.14.0.36054-linux/bin/sonar-scanner

        # Run SonarScanner with Jenkins environment variables
        ./sonar-scanner-5.14.0.36054-linux/bin/sonar-scanner \
            -Dsonar.projectKey=<your_project_key> \
            -Dsonar.organization=<your_organization_name> \
            -Dsonar.host.url=https://sonarcloud.io \
            -Dsonar.login=$SONAR_TOKEN \
            -Dsonar.sources=. \
            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
        '''
    }
}
}
}
