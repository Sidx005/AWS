## Sample NodeJS App
<img width="545" height="245" alt="image" src="https://github.com/user-attachments/assets/64380cc2-4b16-4bfd-98b5-97fc4128fb73" />



## DockerFile

<img width="438" height="210" alt="image" src="https://github.com/user-attachments/assets/47164c41-1a66-455a-9e2b-2c32e2bc72c5" />

## EXPOSE Port: 3000


## AWS ECS 

Creating Clusters using Quickstart Wizard

<img width="583" height="309" alt="image" src="https://github.com/user-attachments/assets/4e3673cb-3c5b-49d5-9f40-b6f69cb2afdc" />


## Get Started Exmple
<img width="491" height="292" alt="image" src="https://github.com/user-attachments/assets/b2cb4413-52f4-428a-a0a7-23e84c2acf1b" />

<img width="469" height="294" alt="image" src="https://github.com/user-attachments/assets/e597ef3e-0efa-4523-a5dc-ea75864a60cf" />


- Container Name
- Image Name
- Repository Authentication
- Memory Limits
- Port Mappings

**Note:** You dont mention 2 ports in ecs like you do in a normal docker run -p 3000:3000
In ECS inside and outside port has to be same, so only a single port is specified.


## HEALTHCHECK

<img width="578" height="243" alt="image" src="https://github.com/user-attachments/assets/ca72c095-2da2-4dd6-9687-2feb933ad1e7" />


## ENVIRONMENTS

<img width="491" height="77" alt="image" src="https://github.com/user-attachments/assets/114263c7-dd04-454c-bb93-cb5b8c5a4548" />


## STORAGE & LOGGING

<img width="548" height="269" alt="image" src="https://github.com/user-attachments/assets/21a81b2f-91da-466b-b033-6294ed42fd13" />

<img width="528" height="169" alt="image" src="https://github.com/user-attachments/assets/9032ae1e-ff64-4efb-a2c9-15620075cf9f" />


## RESOURCE LIMITS

<img width="633" height="130" alt="image" src="https://github.com/user-attachments/assets/4e8c9568-1e7c-4d08-843e-025b90c45ee0" />


## CLICK ON THE UPDATE BUTTON



## DEFINE YOUR SERVICE (LOAD BALANCER TYPE: NONE)

<img width="377" height="214" alt="image" src="https://github.com/user-attachments/assets/3f0ee7ec-6b3f-426b-9a6f-72dfc3789c77" />

<img width="318" height="103" alt="image" src="https://github.com/user-attachments/assets/e29af61f-fca2-491c-8282-72b0fca1ece5" />

<img width="375" height="150" alt="image" src="https://github.com/user-attachments/assets/af53acb4-83f8-415b-81b2-176e228da8d8" />

(It creates separate VPCs)

<img width="362" height="343" alt="image" src="https://github.com/user-attachments/assets/a57a3808-3346-449d-980d-0032d3f21fca" />



### CREATE SERVICE

<img width="385" height="250" alt="image" src="https://github.com/user-attachments/assets/aeb16427-8477-46fc-b305-e09d86322c9b" />



## VIEW SERVICE AFTER SUCCESSFUL CREATION

<img width="398" height="268" alt="image" src="https://github.com/user-attachments/assets/a9966a97-a4ca-4bf9-b9c0-2da92e10491b" />


## TASK DEFINITIONS

<img width="491" height="323" alt="image" src="https://github.com/user-attachments/assets/28c62960-3e9e-44a8-9a04-3573ea835780" />

<img width="573" height="266" alt="image" src="https://github.com/user-attachments/assets/6e9b2962-3bbd-4ad4-b094-8891daec030d" />


## TASK DEFINITION REVISIONS

(Higher the no, latest is the revision)

<img width="403" height="359" alt="image" src="https://github.com/user-attachments/assets/3070cc33-1544-4324-b8d5-b27209663cf2" />


## TASK DEFINTION DETAILS

<img width="513" height="354" alt="image" src="https://github.com/user-attachments/assets/9fa1f5c9-a856-409d-85f1-a83128bcf550" />


## CLUSTERS

<img width="521" height="329" alt="image" src="https://github.com/user-attachments/assets/ba9d1a1d-1d25-48c3-8f42-84df3a564580" />


<img width="710" height="379" alt="image" src="https://github.com/user-attachments/assets/f6632d65-c985-48a1-8fa4-e85a7265f4bb" />


## SERVICE SPECIFICDETAILS

<img width="465" height="187" alt="image" src="https://github.com/user-attachments/assets/c3eeebb8-cc0c-4f41-a6a0-47e753d5540d" />

<img width="594" height="181" alt="image" src="https://github.com/user-attachments/assets/a614a1e9-ab12-480c-9089-e1db792292de" />

<img width="353" height="333" alt="image" src="https://github.com/user-attachments/assets/6310cc09-777c-4bdb-bb85-027ca65d62ee" />



## VIEWING THE APPLICATION

(PUBLIC-IP: PORT eg: 44.211.129.14:3000)

<img width="547" height="220" alt="image" src="https://github.com/user-attachments/assets/27af89ec-ebf9-4613-991f-e21982710abf" />


# DELETING THE CLUSTER (As we would be crwting clusters from scratch without Quickstart Wizard)

1. **Deleting Task**

- GO TO CLUSTERS > DEFAULT
- SELECT SERVICE and Click on DELETE

<img width="222" height="117" alt="image" src="https://github.com/user-attachments/assets/5fa4ce4c-0a61-4472-a593-7168684d14e5" />

<img width="353" height="211" alt="image" src="https://github.com/user-attachments/assets/b711a5ee-bd8b-4be5-911e-ec8ed46a7f3f" />

<img width="522" height="156" alt="image" src="https://github.com/user-attachments/assets/38dffc1a-d314-4809-a11f-48eaf6298bc9" />

2. **DELETE CLUSTER As Well**
   
<img width="593" height="264" alt="image" src="https://github.com/user-attachments/assets/cbc3fa0e-a405-47f1-bf56-fbddb4cbf0aa" />

<img width="381" height="248" alt="image" src="https://github.com/user-attachments/assets/f0ec641d-20a1-40f8-a029-70c50b17c757" />




# CREATING CLUSTER

<img width="528" height="284" alt="image" src="https://github.com/user-attachments/assets/21a48346-4208-46b9-87a0-d946a49b1e54" />



<img width="437" height="305" alt="image" src="https://github.com/user-attachments/assets/b72e63a3-24d2-445c-a9f5-c567dc5942ae" />


<img width="442" height="279" alt="image" src="https://github.com/user-attachments/assets/d419d832-a432-4b7e-a4f0-4bb6e141815c" />

<img width="482" height="263" alt="image" src="https://github.com/user-attachments/assets/71b41cd2-d981-4c97-87a7-0681e58222fa" />

<img width="541" height="227" alt="image" src="https://github.com/user-attachments/assets/8bbf4b30-6222-4303-9dad-6642dcd15643" />


# CREATING TASK DEFINITIONS

<img width="753" height="451" alt="image" src="https://github.com/user-attachments/assets/5bf100eb-8970-4938-8d5f-9a715fef5e9f" />


<img width="693" height="511" alt="image" src="https://github.com/user-attachments/assets/3a6b712f-ddd8-4d6d-b862-5e22a14db751" />


<img width="572" height="433" alt="image" src="https://github.com/user-attachments/assets/13ad6bb3-f0f5-47d9-8a7f-4b9d906416ea" />



<img width="740" height="495" alt="image" src="https://github.com/user-attachments/assets/9dd57b3a-8231-4c0e-bb4a-337b7376392b" />


<img width="463" height="230" alt="image" src="https://github.com/user-attachments/assets/ffaa2227-11dd-42c7-8fe4-bb457b2649cd" />


<img width="564" height="279" alt="image" src="https://github.com/user-attachments/assets/76bf18ea-51ab-4528-ad82-0815bbd4b942" />

### Successfully created Task Defnition

<img width="915" height="242" alt="image" src="https://github.com/user-attachments/assets/9b9fd44e-c1eb-49a2-9c2c-28d273838aa3" />

<img width="865" height="495" alt="image" src="https://github.com/user-attachments/assets/5751971c-3bd4-4f5d-957b-1a98cf99b19a" />


# Creating a Task

## 1. Configure Service

<img width="479" height="467" alt="image" src="https://github.com/user-attachments/assets/9b2c3232-51d2-41db-ad7e-846ed0e01ff7" />

## 2. Configuring Network

<img width="578" height="395" alt="image" src="https://github.com/user-attachments/assets/6993d974-614d-4841-b85f-4da608a39317" />

<img width="458" height="447" alt="image" src="https://github.com/user-attachments/assets/bb8d5cf1-caa4-41a9-807a-ed4b092b98c6" />

<img width="909" height="405" alt="image" src="https://github.com/user-attachments/assets/a353e5be-c2e6-4dcb-a7a0-458a7d9f762e" />

<img width="899" height="387" alt="image" src="https://github.com/user-attachments/assets/23ce3545-28bc-4a41-bbba-651c0751296a" />

<img width="659" height="507" alt="image" src="https://github.com/user-attachments/assets/e11f7bc0-aaa9-4861-8289-9e989ba7528e" />

## 3.Auto Scaling

<img width="659" height="230" alt="image" src="https://github.com/user-attachments/assets/bdd52a95-e5f7-448d-8ab6-0c619cfff387" />

<img width="920" height="446" alt="image" src="https://github.com/user-attachments/assets/2255d113-fb5f-4a28-bc62-48c35c5a6664" />

<img width="832" height="461" alt="image" src="https://github.com/user-attachments/assets/7a3b0366-d100-4689-b1db-a048e46fdd60" />

## Grab pulic IP from task

Each task gets a different IP (which is painful)

<img width="762" height="460" alt="image" src="https://github.com/user-attachments/assets/795939db-cebc-4c2c-8de9-d8f01042d977" />



## Changig the code to deploy and test new changes
(Added !!!! after the heading ECS Project 1 !!!!)

<img width="661" height="389" alt="image" src="https://github.com/user-attachments/assets/8f260796-4d4b-4807-8290-49eedf3644a9" />


Do a Docker build (sudo docker build . -t kodecloud/ecs-project)

<img width="661" height="389" alt="image" src="https://github.com/user-attachments/assets/7e0ee1e4-aee4-49a7-86cb-993b5671ac9f" />

<img width="535" height="171" alt="image" src="https://github.com/user-attachments/assets/539fc96f-4ea4-43d8-9a15-56b0bb7fcbe3" />


<img width="912" height="440" alt="image" src="https://github.com/user-attachments/assets/fba2bcdf-18a1-4896-918d-6b2ad92e49bf" />


## Select Update and Force new rdeployment (For pull latest snbd deploy)

<img width="441" height="494" alt="image" src="https://github.com/user-attachments/assets/a8a228b1-4a25-4d3a-93e2-4dfee9ecaa9f" />

## Creating new Revision (Optional)

<img width="1198" height="634" alt="image" src="https://github.com/user-attachments/assets/5d77153c-d3af-4b2f-9d73-bd9bf7204958" />


## Update Service

<img width="791" height="368" alt="image" src="https://github.com/user-attachments/assets/a207f8d8-2905-4c08-b2ae-7ee0b091f67e" />


<img width="910" height="317" alt="image" src="https://github.com/user-attachments/assets/c69518a0-0a01-4fc1-87fe-b87392b4fba0" />

<img width="899" height="241" alt="image" src="https://github.com/user-attachments/assets/a128e0f1-7b93-4f4e-959a-6fafb02f1198" />


## The prev 2 go to shut down state automatically

<img width="904" height="207" alt="image" src="https://github.com/user-attachments/assets/c066c31a-52eb-4ae9-84ec-32f4c5557604" />


(Load Balancer IP remins constant and gets updated on updating /changing code, consumers consuming frontend would always point the frontend ip to load balancer ip)

