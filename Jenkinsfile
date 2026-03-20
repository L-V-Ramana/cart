@Library('jenkins-shared-library') _

def configMap [
    component :"cart",
    environment  : "dev"    
]

if(!(env.BRANCH_NAME.equalsIgnoreCase('main'))){
    nodejsEKSPipeline(configMap)
}

else {
    echo "already scanned in feature branch"
}
