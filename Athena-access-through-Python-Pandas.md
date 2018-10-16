#this is the query you would like to run on Athena
query = 'SELECT * FROM "devbridge"."bp_forecast" limit 10;'

import boto3
client = boto3.client('athena')
response = client.start_query_execution(
    QueryString=query,
    QueryExecutionContext={
        'Database': 'devbridge' #enter the database name
    },
    ResultConfiguration={
        'OutputLocation': 's3://forecasting-analytics/pandas/path/' #enter the path of the s3 staging directory
    }
)

#The operation is asynchronous and the response of the above is an object that contains a query execution id. #You can check what the status of your query is by doing the following: 
#each result has a unique execution id and this execution id is the last key in s3
execution_id = response['QueryExecutionId']
result = client.get_query_execution(QueryExecutionId = execution_id)
result

print(execution_id)

#read this executed file in pandas
import pandas as pd
import io
s3client = boto3.client('s3')
obj = s3client.get_object(Bucket='forecasting-analytics', Key='pandas/path/'+execution_id+'.csv')
df = pd.read_csv(io.BytesIO(obj['Body'].read()))

df.head()

#to delete the files in the path after the file is read in pandas
s3 = boto3.resource('s3')
my_bucket = s3.Bucket('forecasting-analytics')
for item in my_bucket.objects.filter(Prefix='pandas/path/'):
    item.delete()