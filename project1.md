### c. Project Description ###
My project is about online job-posting, which to provide a platform for employers who are searching someone to fill the job positions. On the home page, there is a registration or log-in block, a search button, a title.           
     
There is only one user called employer, who could be registered or connected with the third party (Google) to log in. Each user has own profile that could update by themselves. The employers could post the jobs on the platform with job_title, location, company, field, job descriptions and so on. In the users’ relationship, they could search users by keywords and follow each other, and find users in follower list or following list, where they could also click the star by following or unfollowing.                  
      
For the job postings, the users could search the job postings by keywords of job_position to get the list of results of the related postings, and they could access to the details on the right hand side. Also, they could click the link of the username to access to the posting list of that user and see more details of the postings.              

In addition, there are anonymous users as well, where the differences are that they could search by indeeed and also search the posting by the keywords of the job_position to get the list of the related results and the details in the right hand side of that page.      
                             
                 
### d. Problem Statement ###
This web application is to help job-hunters to find jobs, and help job-employers or headhunters to find the candidates to fill their empty positions for their company, especially for those just graduated students.      
How do job-employers post the jobs?      
How do job-hunters search the jobs?                     
                                      
                                
### e. Proposed Solution ###
The job-hunter just acts as anonymous uses to search the postings by keywords of the job title and get the related results and details, so that they could contact with the employers by themselves to find a job.                        
The job-employers could submit the job postings, and they could search other employers as friends to follow, whihc is helpful to compare themselves with others. Also, after they found the candidates to fill the job positions, they should delete the corresponding postings. 
               
                             
f. Potential domain objects (>= 3)
Job postings: the employer post them, including the job position, job related major, job location, job description, job salaries
Job applications: the job-hunters submit the application with their resume chosen from the computer (doc or pdf documents)
Following list: the list of friends list of the followings and followers         
              

### g. Potential human users for domain (>= 3) ###
Job-hunter user: the person who wants to search a job         
Employer user: the company’s employer (such as HR) who searches a candidate for specific position for the company 
Anonymous user: the user who doesn't need to register or log in, viewing the page          
Headhunter user: the person who helps many companies to search many candidates and they contact with the applicants and choose some specific candidates to let the company employer to check        
        

### h. Goals the user could accomplish using my Website (>= 3) ###
Job-hunter user: 1. Search the job by fields and/or locations; 2. Get details of the job postings; 3. Follow the employers to get more information in the future; 4. Mark postings as favorite, which could get recommendation list of job postings related to favorites or major fields       
Employer user: 1. Post the job positions of the company; 2. To filter the candidates; 3. Get applicants’ information; 4. Improve the company’s awareness        
Anonymous user: 1. View the page; 2. Get the latest news such as the latest job postings; 3. Search specific words to get the results         
Headhunter user: 1. Post the job positions authorizing by the company; 2. To filter the candidates; 3. Get applicants’ information; 4. Could suggest the applicants to other jobs if possible            
        

### i. Relations with other users (>= 2) ###
Job-hunter user: 1. follow the employer users; 2, follow the headhunter users; 3. follow the job-hunter users       
Employer user: 1. follow the job-hunter users; 2. follow the headhunter users  3. follow the employer users     
Headhunter user: 1. follow the job-hunter users; 2. follow the headhunter users  3. follow the employer users      
               

### j. Relations with domain objects (>= 2) ###
Job-hunter user: 1. marks job postings as favorite; 2. search the postings by keywords; 3. read the postings in details            
Employer user: 1. CRUD job postings; 2. read other users' postings; 3. search the job postings by keywords           
Headhunter user: 1. CRUD job postings; 2. read other users' postings; 3. search the job postings by keywords           
	    

### k. Relations with other domain objects (>= 2) ###
Job postings: 1. a job postings has many job applications; 2. a job postings is filtered into the categories by location and fields;                               
List of followers and followers: the list of followers and followings could have users;



