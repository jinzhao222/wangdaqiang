pipeline {
    agent any

    tools {
        // 指定 JDK 和 Maven 版本（需提前在 Jenkins 全局工具配置中安装）
        jdk 'jdk-17'          // 名称必须与 Jenkins 管理 > 全局工具配置 中的 "JDK" 名称一致
        maven 'maven-3.9.6'   // 同理，需提前配置好 Maven
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                     url: 'https://github.com/jinzhao222/wangdaqiang.git',
                     credentialsId: '1'  // 👉 替换为您的凭据 ID（见下方说明）
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'  // 收集测试报告
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        // 可选：部署到服务器（示例：通过 SSH 启动）
        // stage('Deploy') {
        //     steps {
        //         sshagent(['my-deploy-key']) {
        //             sh '''
        //                 scp target/*.jar user@192.168.1.100:/opt/app/
        //                 ssh user@192.168.1.100 'systemctl restart myapp'
        //             '''
        //         }
        //     }
        // }
    }

    post {
        success {
            echo '✅ 构建 & 测试成功！'
        }
        failure {
            echo '❌ 构建失败！请检查 Console Output'
        }
    }
}