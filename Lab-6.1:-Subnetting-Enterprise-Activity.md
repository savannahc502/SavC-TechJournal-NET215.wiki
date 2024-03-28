Information on this page may be paraphrased or copied from Champlain College materials. Avoid coping as you may be committing plagiarism. This is for note-taking and academic purposes only.

*** 

# Lab 6-1: Subnetting Enterprise Activity

Were were given the following information and asked to fill out a subnetting table: 
* 10.18.0.0/16 Network
* Main Hospital = 700 hosts
* Patient Wireless = 650 hosts
* Community Health Center = 300 hosts
* Outpatient Clinic = 180 hosts
* Rural Clinic North = 50 hosts
* Rural Clinic South = 50 hosts

Solved it in the following order according to the chart (went over in class): 

| Location | CIDR | Mask | Network Address | First Usable IP | Last Usable IP | 
| -------- | ---- | ---- | --------------- | --------------- | -------------- | 
| M. Hospital | /22 | 255.255.252.0 | 10.18.0.0 | 10.18.0.1 | 10.18.3.254 | 
| P. Wireless | /22 | 255.255.252.0 | 10.18.4.0 | 10.18.4.1 | 10.18.7.254 | 
| C. Health Center | /23 | 255.255.254.0 | 10.18.8.0 | 10.18.8.1 | 10.18.9.254 | 
| O.P. Clinic | /24 | 255.255.255.0 | 10.18.10.0 | 10.18.10.1 | 10.18.10.254 | 
| R.C. North | /26 | 255.255.255.192 | 10.18.11.0 | 10.18.11.1 | 10.18.11.62 | 
| R.C. South | /26 | 255.255.255.192 | 10.18.11.64 | 10.18.11.65 | 10.18.11.126 | 

Utilize the Notes Here for VLSM: 
* https://github.com/savannahc502/SavC-TechJournal-NET215/wiki/Week-6-Preview%3A-Subnetting-and-VLSM#week-6-preview-quiz-notes 
