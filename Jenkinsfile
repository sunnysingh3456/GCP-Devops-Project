pipeline {
  agent any 
   
   environment {
     IMAGE_NAME = "gc-dev-pro"
     NAMESPACE = "dev"
     }


     stages {

       stage('Verify tools') {
         steps {
	   sh '''
	      echo "==== Docker version ==="
	      docker --version

	      echo "=== kubectl version ==="
	      kubectl version --client

	      echo "=== kubernets Cluster ==="
	      kubectl get nodes
	      '''
	      }
	    }

	 stage('build docker image') {
	   steps {
	    sh '''
	      docker build -t ${IMAGE_NAME}:latest .
	      '''
	      }
	    }

	 stage('create Namespace') {
	   steps {
	     sh '''
	       kubectl apply -f k8s/namespace.yaml
	        '''
		}
	}

	 stage('Deploy application') {
	   steps {
	     sh '''
	       kubectl apply -f k8s/deployment.yaml
	        '''
		}

	}
	 stage('Rollout Status') {
	   steps {
	    sh '''
	      kubectl rollout status deployment/flask-app -n dev 
	      '''
	      }
	 }
	  stage('create service') {
	   steps {
	    sh '''
	      kubectl apply -f k8s/service.yaml
	       '''
	       }
       }
        
	stage('Validate Deployment') {
	  steps {
	    sh '''
	            echo "===================="
                    echo "Namespaces"
                    echo "===================="
                    kubectl get ns

                    echo "===================="
                    echo "Deployments"
                    echo "===================="
                    kubectl get deployment -n ${NAMESPACE}

                    echo "===================="
                    echo "Pods"
                    echo "===================="
                    kubectl get pods -n ${NAMESPACE} -o wide

                    echo "===================="
                    echo "Services"
                    echo "===================="
                    kubectl get svc -n ${NAMESPACE}
                '''
		}
	}

}

post {

    success {
      echo ' Success: application deployed successfully'
      }

    failure {
      echo 'Failure: pipeline failed'
      }
     
    always {
      echo 'Pipeline execution completed'
       }

  }
}



