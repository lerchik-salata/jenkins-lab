pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Клонування репозиторію...'
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                echo 'Налаштування середовища...'
                sh 'python3 --version'
                sh 'pip3 install pytest --quiet'
            }
        }

        stage('Build') {
            steps {
                echo 'Перевірка синтаксису коду...'
                sh 'python3 -m py_compile app.py'
                echo 'Код скомпільовано успішно!'
            }
        }

        stage('Test') {
            steps {
                echo 'Запуск тестів...'
                sh 'python3 -m pytest test_app.py -v --tb=short'
            }
        }

        stage('Report') {
            steps {
                echo 'Генерація звіту...'
                sh '''
                    echo "<html><body>" > report.html
                    echo "<h1>Результати тестування</h1>" >> report.html
                    echo "<p>Дата: $(date)</p>" >> report.html
                    echo "<p>Репозиторій: jenkins-lab4</p>" >> report.html
                    python3 -m pytest test_app.py -v --tb=short >> test_output.txt 2>&1 || true
                    echo "<pre>$(cat test_output.txt)</pre>" >> report.html
                    echo "</body></html>" >> report.html
                    echo "Звіт збережено у report.html"
                '''
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline виконано успішно! Всі тести пройдено.'
        }
        failure {
            echo '❌ Pipeline завершився з помилкою!'
        }
        always {
            echo 'Pipeline завершено.'
        }
    }
}