pipeline { 
      agent any 
            stages { 
                  stage('Build') { 
                        steps { 
                              echo "Building branch: ${env.BRANCH_NAME}" 

                        } 
                  } 
                  stage('Test') { 
                        steps { 
                              echo 'Running tests...' 
                        } 
                  } 
            }  
            post { 
                  success { 
                  echo 'Pipeline succeeded!' 
                  } 
                  failure { 
                  echo 'Pipeline failed.' 
            } 
      } 
} 