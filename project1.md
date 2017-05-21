### c. Project Description ###
My project is about online job-hunting, which to provide a platform for people who are searching jobs. On the home page, there is a registration or log-in block (the user role), a search bar, a title, an activity list of recent news such as the latest job postings.       
There are two users, employers and job-hunters (also could have headhunters), which could be registered or connected with the third party to log in, such as Facebook. Each user has own profile that could connect with the data on the profile of other social media, such as Linkedin that could improve the profile professionally. The employers is to post the jobs on the platform with job positions, job locations, job descriptions and job salaries. The job-hunters could submit the application with their own resumes for the interested job postings, which could be marked as “favorite”, and the employers could get the applications of the postings. In the users’ profile, there is a favorite list that marked before, and also there will be a recommendation list that related to the major and favorites. For the relationship, the job-hunter could follow the employer to get more information if the job-hunter is interested in.      
For the job locations, there are many locations, not limited to the United States. There is a filter that the job postings posted by the employers are classified into the location information. There is a search bar for users to search specific jobs. In addition, there are anonymous users as well, where the differences are that they could view the page and use the search bar to search specific information and get the list of the results, but when they want to click the title, there will be a pop up window to ask for registration or log-in. For the logged-in users, they could view the details of the search results and apply for the jobs.        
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



