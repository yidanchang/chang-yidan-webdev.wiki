### c. Project Description ###
My project is about online job-posting, which to provide a platform for employers who are searching someone to fill the job positions. On the home page, there is a registration or log-in block, a search button, a title.           
     
There is only one user called employer, who could be registered or connected with the third party (Google) to log in. Each user has own profile that could update by themselves. The employers could post the jobs on the platform with job_title, location, company, field, job descriptions and so on. In the users’ relationship, they could search users by keywords and follow each other, and find users in follower list or following list, where they could also click the star by following or unfollowing.                  
      
For the job postings, the users could search the job postings by keywords of job_position to get the list of results of the related postings, and they could access to the details on the right hand side. Also, they could click the link of the username to access to the posting list of that user and see more details of the postings.              

In addition, there are anonymous users as well, where the differences are that they could view the page and use the search bar to search specific information and get the list of the results, but when they want to click the title, there will be a pop up window to ask for registration or log-in. For the logged-in users, they could view the details of the search results and apply for the jobs.        
Moreover, the users could invite other friends on other social media.                
             

### d. Problem Statement ###
This web application is to help job-hunters to find jobs, and help job-employers or headhunters to find the candidates to fill their empty positions for their company, especially for those just graduated students.      
How do job-hunters search for the jobs?      
How do job-hunters apply the jobs?        
How do job-employers or headhunters submit the job postings?        
             

### e. Proposed Solution ###
The job-hunter register as a job-hunter and improve his profile, especially major (field). The job-hunter could search location or field/major for key words to get the list of job postings as results. They could mark as favorites and in the profile, they could get list of favorites and also recommendation list of related favorites or major.          
The job-hunter apply the jobs by his resume chosen from his computer or he could upload his resume in the profile and submit the application directly using the resume in the profile.          
The job-employers could submit the job postings, adding the filter by location and fields/majors, and after they found the candidates to fill the job positions, they should delete the corresponding postings. The headhunter could be authorized by the job-employers and replace the job-employers to post the job postings to find the candidates and provide the chosen candidates for the job-employers.         
               

f. Potential domain objects (>= 3)
Job postings: the employer post them, including the job position, job related major, job location, job description, job salaries
Job applications: the job-hunters submit the application with their resume chosen from the computer (doc or pdf documents)
Categories by location or jobs: the list of jobs that could be classified into the location information or fields
Lists of favorites: including the job postings that marked as favorite before         
              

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
Job-hunter user: 1. follow the employer users; 2, follow the headhunter users; 3. invite friends as job-hunter users       
Employer user: 1. follow the job-hunter users; 2. follow the headhunter users       
Headhunter user: 1. follow the job-hunter users; 2. follow the headhunter users         
               

### j. Relations with domain objects (>= 2) ###
Job-hunter user: 1. marks job postings as favorite; 2. submits/cancel job applications; 3. search the categories by locations and fields            
Employer user: 1. CRUD job postings; 2. download job applications; 3. filter into the categories by locations and fields           
Headhunter user: 1. CRUD job postings; 2. download job applications; 3. filter into the categories by locations and fields          
	    

### k. Relations with other domain objects (>= 2) ###
Job postings: 1. a job postings has many job applications; 2. a job postings is filtered into the categories by location and fields; 3. a job postings could be in many lists of favorites           
Job applications: 1. a job application (resume) could be submitted to many job postings; 2. a job application could be mark as favorite into the list of favorites             
Categories classified into location and fields: 1. the categories including the job postings filtered by location and fields; 2. the categories could be in the list of favorites           
List of favorites: 1. the list of favorites could have job postings; 2. the list of favorites could have job applications; 3. the list of favorites could have categories classified into location and fields



