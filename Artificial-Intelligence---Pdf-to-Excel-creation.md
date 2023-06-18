## Welcome to the Artificial Intelligence Use Case for AKCS.

The solution for the AI service is built on top of Microsoft Azure. The workflow is as follows: 

1. Data is placed by the user in the Azure container. 
2. The Triggered flow in Power automate is kick started when the data is in container. 
3. The power automate logic, picks the data from the pdf and extracts the data to flow into the database and creates a blob of the pdf once the process is successful. 
4. Further from the database, the Azure function app triggers the function to run the NLP Algorithm to further classify the bank transaction and create a report based on the given template in the form of excel. 

