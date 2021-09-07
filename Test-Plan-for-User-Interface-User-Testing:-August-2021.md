# Usability test plan: COVID-Net UI
Written by Alana Fialkoff

This is the usability test script we used when testing how users navigate the COVID-Net UI, a predictive tool for identifying COVID-19, in July 2021. We tested a total of 4 users in a clinical context:
 
**Clinical:** Real-world medical professionals querying scans for real patients in real time. Doctors / Radiology practitioners making assessments or diagnoses based on patient imaging, or radiology technicians not making diagnoses but concerned with image processing, quality, etc.

We hoped to but were not able to test any users in a research context:

**Research:** Researchers querying radiology scans for study over time. (May not be a large group participating in the test, but if hospitals volunteer this level of staff to participate we should account for it.)

We tested clinical and research scenarios across five use cases:
1. Create new COVID-Net predictive analysis via patient MRN (anonymized with lookup table)
   1. Front chest X-Ray
   1. Back chest X-Ray
1. Look up existing COVID-Net predictive analysis in the system (given patient MRN)
1. Determine COVID-Net prediction for given patient and compare to actual patient outcome (Retrospective analysis)
   1. Normal lungs patient
   1. Pneumonia patient
   1. COVID patient
1. Examine patient imaging and ensure it works as expected
   1. Normal lungs patient scan
   1. Pneumonia patient
   1. COVID patient
1. Generate a PDF report of patient predictive analysis, and assess whether or not the output would be useful and its formatting is sensible.

## Testing procedure

User testing will happen remotely via a video sharing platform: Google Meet. Each scenario will be carried out in the COVID-Net UI with users verbally demonstrating and talking through how they’d carry out each query in the UI, with their desktop shared from their own screen.

### Introduction
[User enters video platform, no screen share]

Hi, welcome! Thank you for coming. My name is ____ and I’ll be guiding you through today’s session. 
Currently, we’re in the process of building a new interface for COVID-Net so that radiologists and researchers can query, view, and analyze patient scans in a more streamlined way. We’re asking users  to test the interface to see if it works in ways that are intuitive and useful to real-world radiologists like you. This session should take around [TIME], but don’t worry about being timed — we’re here to test the design and program itself, not you!

Throughout this test, you’ll use the data provided to create, query, and evaluate patient predictive analyses. The test uses images you likely haven’t seen before; imagine, for today’s purposes, that you’ve seen them before.
Also, keep in mind that this test is meant to test the COVID-Net user interface and whether it works intuitively and comfortably for you, rather than the validity of its predictions. Also note that this test isn’t meant to test you, but rather observe how you interact with the COVID-Net UI so that we can best optimize the user experience for medical professionals like you.
During this test session, we’ll use anonymized tokens to lookup sample data in the UI for testing purposes. For convenience, you were sent a copy of this look up table before this test to print out. Do you have access to this table? 
[If yes, continue. If not, share the form with them now in the chat of the video meeting, it’s OK if they don’t have it printed out, and the MRN numbers they need for lookup are within the test script: 

| Diagnosis type | Anonymized token | Tasks |
|----------------|------------------|-------|
| Normal         | MRN DAI000290    | 1, 3  |
| Pneumonia      | MRN DAI000927    | 2, 3  |
| COVID-19       | MRN DAI000322    | 3, 4  |

As we move through each image search scenario, think out loud as much as possible. Say what you’re looking at, thinking, and trying to do. 
There are no right or wrong answers; we’re looking to see how real-world users navigate and interact with the interface. Be as honest and blunt as possible! We want to know what works and what needs improvement so that we can optimize the COVID-Net UI for real-world use cases.
If you have any questions throughout our session today, don’t hesitate to ask! I may not be able to answer them right away because we want to see how you interact with the interface on your own. If you still have questions at the end, we can tackle them then.
During our session, we’ll be recording what’s on your screen and what you say. This won’t be seen or heard by anyone outside of this project. Do we have your permission to record your insights during this session for the purpose of bettering the COVID-Net project?

[If the user gives verbal consent, begin the recording.]

Do you have any questions so far?

[Answer any of the user’s questions.]

Okay, let’s begin. 

I’m putting a link in the chat to today’s testing environment. Why don’t you go ahead and navigate to that link, then share your screen?
[Using Google Meet chat, send the user a link to a controlled testing environment https://covidnet.chrisproject.org and provide the username and password. The password for all accounts is <removed>.

### 1. Create new COVID-Net predictive analysis via patient MRN 

[Navigate to the COVID-Net UI landing screen.]

For this section, please have your anonymized token lookup table on hand.

Imagine you’re a radiologist at your current medical institution. Your systems have the COVID-Net UI  installed, and you use this system to search, select, and view, and analyze patient images in your hospital database. 

Let’s walk through a scenario in which you’ll need to use COVID-Net to create a new predictive analysis for a specific patient based on their MRN.

George Smith (MRN DAI000290), came in on May 31, 2020 for a chest scan. Can you guide me through how you’d search for and select this patient’s scan from that day? 

[The user searches for Patient MRN DAI000290 and looks through image data results.]

Next, in order to draw conclusions about George Smith’s condition, you’ll need to run their scans through the COVID-Net predictive analysis. Can you show me how you’d select your desired scans and submit them for analysis?

[The user selects their desired images and submits them for predictive analysis. Please note which scans the user selects. If the user asks, there are two scans from 5/31/20 and they may select both for the analysis.]

Great. That concludes our first task, creating a new predictive analysis based on Patient MRN. Do you have any questions or concerns about carrying out this workflow?

### 2. Look up existing COVID-Net predictive analysis in the system (given patient MRN)

[Navigate back to the COVID-Net UI landing screen.]

Imagine you’re the same radiologist at your medical institution. Let’s walk through a scenario in which you’ll need to use the COVID-Net UI to find and view a patient’s existing predictive analysis.

Clinical 
Let’s say today is February 19, 2020. Last month, back on January 26, 2020, a patient (MRN DAI000927) was examined, treated for a mild chest cold, and discharged. Now, a few weeks later, they’re back in the emergency room with worsening lung symptoms. They have been tested for COVID-19 but are awaiting test results. In the meantime, you can examine their predictive analysis from their previous visit to evaluate the likelihood that they’ve contracted COVID-19 or pneumonia.

Walk us through how you’d retrieve the existing predictive analysis for this patient’s scans from last month, taken on January 26, 2020.

[The user queries for this patient’s predictive analysis from scans taken on their previous hospital visit using Patient MRN DAI000927.]
Research
Imagine you’re a researcher working on a study exploring the long-term effects of a gas leak in the Boston area. You’ve been studying a specific group of impacted subjects for two years, and now several of them have been hospitalized with respiratory symptoms. You’d like to see if any common lung susceptibilities or damage sustained from the incident have increased this test group’s likelihood of contracting pulmonary diseases like pneumonia or COVID-19 compared to  the normal-lunged subjects in your control group.

In order to evaluate this possibility, you’ll need to review past predictive analyses to determine if there are any standout parallels between subject scans, current symptoms, and their predictive diagnosis for normalcy, pneumonia, or COVID-19.

Can you walk us through how you’d retrieve one existing predictive record as part of your comparative analysis? For this task, please find a predictive analysis for Patient MRN DAI000927 made on February 19, 2020 (02/19/2020).

[The user searches for any existing predictive analyses for Patient MRN DAI000927 from images taken on 02/19/2020.]

This concludes our second task, finding existing image data in COVID-Net. 

Do you have any questions or concerns about accomplishing this task in the COVID-Net UI?

Is querying by Patient MRN for past data sufficient for accomplishing this type of task?

Do you find this task’s process useful for something like a research-based comparative analysis? If not, what could be improved?
[what are we comparing against ? ]

### 3. Retrospective analysis: Determine COVID-Net prediction for a given patient and compare to the actual patient outcome 

[Navigate back to the COVID-Net UI landing screen.]

The COVID-Net UI allows for retrospective analysis, consulting a patient’s predictive analysis after their diagnostic outcome. In this test section, you’ll compare three different COVID-Net predicted outcomes (normal, pneumonia, and COVID-19) to a patient’s actual end result.

[Note: The predictive analyses may take some time, so have the user go ahead and enter in each of the 3 analyses and then come back to compare COVID-Net’s results with the patient diagnosis.]
Normal lungs (MRN DAI000290)
A patient who arrived at the hospital on September 22, 2020 exhibited shortness of breath, cough, and other pulmonary symptoms. After several days of treatment, they’ve been diagnosed as asthmatic but not ill, and have been discharged with a prescription for an inhaler. As you close out this patient’s paperwork, you’d like to verify their outcome with their COVID-Net predictive analysis to see if the UI’s prediction aligned with your staff’s findings.

Walk us through how you’d create a new predictive analysis for chest X-rays taken on September 22, 2020 of a patient with MRN DAI000290 and evaluate it in comparison to their actual normal lungs result.

[The user carries out this task for a normal lungs patient using MRN DAI000290.]

Pneumonia (MRN DAI000927)
A patient who spent five weeks in intensive care succumbed to what’s on file as a pneumonia diagnosis. Given the rise of local COVID-19 spread rates, you figure it may be wise to consult their last predictive analysis scan to verify that the COVID-Net UI didn’t predict a COVID-19 likelihood that might complicate their post-mortem diagnosis.

How would you go about creating a new predictive analysis for the most recent chest X-rays taken of patient with MRN DAI000927 and evaluate the resulting prediction in comparison to their actual pneumonia result?

[The user carries out this task for a pneumonia patient using MRN DAI000927.]
COVID-19 (MRN DAI000322)
After their discharge on July 18, 2020, Patient A from a shared surgery recovery room exhibited COVID-like symptoms. Patient A contacted the hospital three days after discharge to inform the hospital that they received a positive COVID test. 

Contact tracing reveals one patient (Patient B) could have been exposed in the same recovery room. Patient B was asymptomatic, and happened to undergo a chest X-ray before their surgical procedure on July 13, 2020. Patient B has since received a positive COVID test, and they’ve begun to exhibit mild symptoms.

Now that COVID-19 is a verified factor, you’d like to consult how accurate the COVID-Net UI could have been in predicting Patient B’s actual COVID-19 diagnosis before they became symptomatic. Please create a new predictive analysis for Patient B (MRN DAI000322) using the chest X-rays taken in preparation for their procedure on July 13, 2020.

[The user carries out this task for a COVID-19 patient using MRN DAI000322.]

[If the user had been waiting on processing, have them go back through each patient and compare the COVID-Net prediction with the patient outcome, from normal to pneumonia to COVID.]

Do you have any questions or concerns about carrying out a retrospective analysis in the COVID-Net UI?

### 4. Patient imaging screen: Evaluate functionality and usability in a clinical context

[Navigate back to the COVID-Net UI landing screen.]
 
In this test segment, you’ll use the COVID-Net viewer to determine whether the patient imaging capabilities within the UI works as expected for your day-to-day use. As you navigate the COVID-Net viewer, consider how it would satisfy your day-to-day use cases.
COVID-19 patient scan (MRN DAI000322)
Navigate to a sample COVID-19 patient scan using the patient’s anonymized MRN DAI000322, found in your token table. [It doesn’t matter which study date.] 

Poke around: Zoom in, zoom out, click and drag, alter the brightness/contrast. Does this imaging screen allow you to examine the images as needed? 

[The user explores the COVID-Net viewer functions using a scan filed under MRN DAI000322.]

Can you read me some data from this screen, like the patient date of birth, predictive percentages, etc.?

[The user reads off those data points to ensure readability of text on-screen.]

Zoom in. Zoom out. Pan. Change brightness and contrast.

Are any functions or features in the viewer difficult to use or understand?

 [Note any areas or features the user mentions.]

Now, let’s imagine this scan is one you’ve run for a patient. The COVID-Net UI offers predictive analysis for lung scans, shown as decimal values and percentages. Would you prefer to have these COVID-Net predictions or diagnoses presented to you before you visually inspect the image yourself, or after? Why?

Would this COVID-Net prediction (shown in the probability circle graphs) help you confirm your own visual diagnosis?

If the COVID-Net result conflicted with your visual diagnosis of the image, would you investigate further, and if so, how?

Does this viewer fulfill your day-to-day needs for evaluating and analyzing patient scans? If not, what kind of added features or capabilities would make it more useful?

The COVID-Net UI provides a predictive analysis based on artificial intelligence (AI). How would an AI tool like COVID-Net factor into your decision-making process? 


This concludes our test section on the functionality of the COVID-Net patient imaging screen. Do you have any questions or concerns about this part of the UI?

### 5. Generate a PDF report of a patient’s predictive analysis

[Return to the COVID-Net UI landing screen.]

Within the COVID-Net UI, users can generate a PDF file report of any patient’s predictive analysis. Walk us through choosing and rendering a PDF file report of  a scan of your choice.

Is a PDF output and formatting useful to you in real-world context? Is the PDF rendering process intuitive?
Conclusion
Thank you for taking the time to help us test the COVID-Net user interface. Were there any parts in these workflows that didn’t work for you that stand out to you?

[OPTIONAL: Ask the user to elaborate on their experiences. Pose follow-up questions about specific tasks, if they arise. Some general questions to cover:

Are there any functions or tasks that are unclear or don’t support your typical workflow?


Is the design intuitive for you? Does the workflow align with your day-to-day job functions?


Are there any aspects of the program design or behavior that don’t work for you? Why?


Are there any points in the workflow where you were lost or confused?


Right now, the COVID-Net UI only allows you to search by Patient MRN. Would  searching by other criteria (date, name, etc.) be useful to you?


Are there any pain points that aren’t addressed in this design’s workflow, but should be? ]

Thank you again for joining this test session today. Your thoughts and feedback will help us build a smoother COVID-Net experience for users just like you.

[There may be some wrap-up small talk here.]

Have a great rest of your day!
