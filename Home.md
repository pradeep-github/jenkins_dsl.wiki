Welcome to the jenkins_dsl wiki!


echo ARTIFACT=$(ls -1 target/Convert*.jar | tr '\n' '\0' | xargs -0 -n 1 basename)  | cat -  ${ENV}.properties  > temp && mv temp  ${ENV}.properties

**python createOrUpdateLambda.py $FUNCTION $ROLE $ARTIFACT $HANDLER $SUBNET $SG $RUNTIME $MEMORY $TIMEOUT **


python /home/ec2-user/new_volume/workspace/tmp/${OPERATION}.py ${FUNCTION} 
where OPERATION is getLambda or deleteLambda and FUNCTION is cellConverterFn,htmlConverterFn,slideConverterFn
