# COVID-Net User Testing
## Analysis & Recommendations Mini-Report

2 August 2021
Máirín Duffy ([@mairin](https://github.com/mairin))

# Overview

The user testing we completed involved 4 clinical radiologists driving the COVID-Net UI and sharing their screen with test administrators who observed their usage of the UI and walked them through 5 task scenarios: 

1. Creating a new COVID-Net predictive analysis
1. Finding and examining a previously-completed COVID-Net predictive analysis
1. Creating a series of retrospective COVID-Net predictive analyses for a set of 5 patients, and examining the predictions in comparison to the actual patient outcome
1. Examining radiological images using the COVID-Net UI radiology viewer and comparing its functionality and usability to radiology viewers they are accustomed to using
1. Generating a PDF report of the COVID-Net predictive analysis 

The analysis here will provide you with an overview of how successful the COVID-Net UI was as of July 2021 at enabling radiologists to perform the above 5 tasks. User testing’s primary outcome is to identify issues / deficiencies for the achievement of specific tasks. We did not test tasks outside of these 5. 

The recommendations here will provide you with suggestions from a UX design perspective on how best to resolve the issues identified in the analysis. These are not the only way to resolve these issues, but are suggestions made on the basis of our understanding of what is achievable given the current state of the project and how the code works. Where possible, we will also suggest long term / ideal solutions that may not be achievable within the current COVID-Net UI roadmap, but could be worked on at a later time.

# Analysis & Recommendations

## High-Level / Overarching Feedback

### 1. Workflow incompatibility

The workflow we used in this test would be atypical for the radiologists as we discovered in conversation with them. Radiologists typically work from a PACS queue of images to read in order from oldest to newest as their work queue, and do not typically open up extra tools to do one-off analyses.


One tester, Participant #2, expressed a strong desire to interact with COVID-Net as a report she could order by pressing a button / etc. in the PACS viewer tool she typically always uses when doing radiology reading. Participant #3 explained that at least at his current hospital, radiologists do not load extra, separate tools like the COVID-Net UI on top of their typical tools.

Participant #2's feedback was very detailed around how as currently configured, COVID-Net would not work with her existing workflow and reviewing the detailed notes on her test regarding this is pretty instructive. Her #1 concern was the amount of time it took for the COVID-Net analysis to run. She did not understand why she would have to submit individual studies to COVID-Net. She wanted her entire work queue (“inbox”) to be submitted COVID-Net in an automated fashion, so they would be processed the predictions ready to view by the time she started reading through her queue. 

#### Recommendations:

- Investigate the possibility of also offering COVID-Net analysis as an API that can be called from typical PACS viewing software, or developing a plug-in compatible with popular PACS viewing software suites to provide an experience more integrated with radiologists’ workflow.
- Conduct some perf testing to figure out why the COVID-Net analysis is taking so much longer than it used to previous to usability test deployment, to see if it can be sped up.
- Offer the ability to batch submit analysis for a list of studies to read.

## Create a New Analysis

### 1. All testers experienced confusion about how to create a new analysis.

By far this was the most prevalent usability issue across all test sessions.

Testers saw a list of previous analysis as their first view into their logged in COVID-Net experience, and their mental model of how they work with images lead them to believe the list in the system was similar to a work queue from a PACS server. So they believed the list of past analyses was a list of patient records from PACS that they could choose from to create an analysis.

I believe the issue here is that new users are presented with a list of past analyses right away. If they were presented with the controls to create a new analysis *first*, then their mental model would be better aligned towards creating new analyses as the primary task in COVID-Net rather than the current design which elevates reviewing past analyses as the primary task by presenting it first.

#### Recommendations:

- Swap the create new analysis and dashboard nav bar items so that create new analysis appears first.  
- Rename “Dashboard” to “Prediction History” or something similar.
- Load the create new analysis page first. Think of this as akin to when you open up your search engine of choice in a browser - in fact your browser may open to your search engine of choice by default. You get a simple search box and not a list of search history or results by default.

### 2. When looking up MRN on create new analysis screen, the list of studies on the left is not always in date order.

During Participant #3's test, when he created a new analysis with #DAI000927, the list of studies on the left were not in chronological order.

![screenshot](images/2021aug-uxtest-01.png)

#### Recommendations:

- Always list studies in reverse chronological order when displaying MRN results here: most recent study on top down to least recent studies.

### 3. Clearer link between left panel and right panel on the patient lookup results on the create analysis screen.

It was unclear for some testers that as they selected studies in the left panel of the create new analysis screen, that the right side was updating accordingly. Likely this is exacerbated due to repetitive, filler metadata on the test data. However, a stronger visual link between the left panel and right panel would definitely improve the usability of this screen.

#### Recommendations:

- Update according to mockup below, and implement grey background with white boxes as originally mocked up for this screen to better divide and frame content to lead the eye correctly to understand the relationship between the panels. This includes highlighting the currently-selected study on the left panel, and adding the study date above the study name in the right panel (see screenshot below.)

![screenshot](images/2021aug-uxtest-02.png)

### 4. On lower-resolution screens, “create analysis” button in upper right corner of screen is not visible and can take a lot of scrolling to reach

Participant #2 had a screen with a considerably low vertical resolution and her scrolling journey up to the create analysis button was pretty far as observed during the test, and if she hadn’t happened to notice that button, she may have missed it and would have been stuck.

#### Recommendations:

- Have the area where the create analysis button is in the upper right corner stay statically aligned with the top of the screen even when scrolling down, so the button is always visible.

### 5. On Participant #1's test, the selected series checkboxes went blank during image submittal

When submitting a new analysis, when she hit analyze, the checks inside the selected scan checkboxes went blank. It was a little confusing because they were visibly blank for just long enough before the page reloaded that a bit of uncertainty was introduced as to whether or not the analysis would work.

#### Recommendations:

- Investigate checkbox blanking issue, try to reproduce, and address so checkboxes do not blank out on submit but remain checked.

### 6. Search filter limited to MRN

Multiple testers commented they would prefer the ability to search by patient name OR MRN.

#### Recommendations:

- Add ability to look up patient studies via patient name as an option instead of just MRN on the create analysis screen.

## Understanding COVID-Net Predictions

### 1. No testers experienced any issues locating or interpreting the COVID-Net predictive analysis values or understanding their meaning during this test.

No recommendations needed; current layout of predictive analysis results works well, bravo!

### 2. When asked, testers expressed a desire to only see the COVID-Net predictive analysis values after conducting their own reading of the radiological images.

Participant #1 explained this preference thusly, “Having the information before will bias the image interpretation, so I would prefer to come up with an interpretation, then use this tool to see if it agrees with my thinking.”

The presumption with the COVID-Net UI as currently functioning is that a radiologist would already have read a given image, and would be consulting the COVID-Net UI to generate an analysis to check their work.

Note that the current “past predictive analysis” list in the COVID-Net UI does hide the COVID-Net predictive analysis results under a disclosure triangle, so the UI currently does also accommodate this preference.

#### Recommendations:

- If the suggestion is taken up to develop a plugin or API of some sort to enable COVID-Net analysis to be run and evaluated directly from the pre-existing PACS viewer software in use at hospitals, it should definitely hide the results from view and only display them on click to not “spoil” the reading for the radiologist.

## Viewing Past Analyses

### 1. Search filter limited to MRN

Every user when trying to locate past predictive analyses for specific dates in the task had to manually scan the list for the date and at least a couple commented it would be nice to be able to filter or sort the list by date.

#### Recommendations:

- Add the ability to filter the past analyses list by date

### 2. No partial search or fuzzy matching in MRN filter, caused confusion across tests

The MRN search box for past analyses was pretty unforgiving and a number of copy/paste errors, extra spaces, added dashes, etc. caused a lot of confusion and delay in finding past analyses.

One thing that was evident in at least a couple of the tests reviewing the video carefully was that the testers were taken aback that as soon as they started typing in the text filter box, the list on the bottom blanked out. They felt as they typed “DAI”... there were no matching hits and something was wrong, and they had to be encouraged to keep typing.

It seems the system only searches when typing stops and doesn’t do any partial matches, which makes the users feel as if there are no hits possible and that it’s not worth the effort to complete typing the full MRN number. [Note that this appears to be a ChRIS backend limitation... the search is searching on feed titles right now. ChRIS doesn't allow for fuzzy match on feed names.]

#### Recommendations:

- Instead of blanking out the list of past analyses when user focuses on MRN search filter, have an empty list message that gives instruction on “Type the **entire** MRN number you are looking for and any matches will appear here. Partial MRN search is not possible.”
- Alternatively, do not remove any visible past analyses in the list when user is actively typing in the search filter box, instead grey out the background of items that do not match, highlight the ones that do (use same color codes as “processing” mode of list rows) and when user completes typing / hits enter hide the greyed out rows.
- Even better, implement partial string matching so if I type “DAI” in the search box with the current set of test data, all the past analyses with that string will appear.

### 3. Multiple listings for same analysis caused confusion for one tester

The system allows for the same exact selection of images to be submitted for analysis over and over, resulting in multiple listing in past analyses list for the same exact set of images.

#### Recommendations:

- If an analysis has already been submitted with the same image and model selection, instead of running the analysis, notify the user the analysis has already been run and link to the results.
- If the same analysis was run and the results appear in the list multiple times, hide the extra copies of it.

### 4. Patient name not listed in past analyses list row

The past analysis results only lists MRN and not patient name, making the location task a little more difficult as it involves scanning long MRN numbers rather than looking for a recognizable patient name.

From participant #1's test: “Querying by MRN question: her experience with PACS, when you have numbers with lots of zeros, it is easy to confuse numbers and pull up the wrong patient. Sometimes it is easier to search by name. So having both options is sometimes better, to have either the name or the MRN number.”

#### Recommendations:

- Display patient name in past analyses table, perhaps underneath the MRN number and rename the “Patient MRN” column label to “Patient”

## Radiology Viewer

### 1. Difficulty accessing windowing and panning functionality, inaccurate tooltips for toolbar

The majority of testers used MacBooks, which depending on hardware might provide only one button for clicking (typically users can configure two finger clicks to be equivalent to a right-click on a PC.) 

The zoom button is labeled “LMB + drag” but clicking and holding the left mouse button and dragging results in a small thumbnail copy of the X-ray image sticking to the mouse pointer and moving around on canvas. When you release the mouse button, dragging the mouse button-free then *pans* the image. It is unexpected that the controls would be accessed by not holding down the appropriate button.

The only reliable way to zoom appears to be the scroll wheel. This was the main functionality the testers were able to access somewhat easily using the radiological viewer.

The pan button is labeled “Scroll” but scrolling does not pan. It also says “Shift LMB drag up to zoom.” Shift LMB drag up to zoom does zoom, but why is this tip on the pan button? It seems the labels are swapped between the two controls.

The majority of testers used MacBooks, which depending on hardware might provide only one button for clicking (typically users can configure two finger clicks to be equivalent to a right-click on a PC.) 

The buttons are not sticky, so they appear to do nothing but offer tool tips.

In trying to figure out how to make the windowing, zoom, and pan work, the image would sometimes get stuck in a corner or the brightness would get stuck at an extreme level (dark or bright). It appears double-clicking the image will reset it, but it would be nice to have a reset button as well to reset to the default zoom, position, and windowing level.

Finally, one of the four participants didn’t understand LMB and RMB as acronyms for left mouse button and right mouse button.

Recommendations involve a revision of how the controls work.

#### Recommendations:

- Zoom controls:
  - Left click (hold) + drag
- Windowing controls:
  - Right click (hold) + drag
  - Shift + left click (hold) + drag [offer this for unibutton touchpad users]
- Pan controls:
  - Middle click / scroll wheel press (hold) + drag
  - Ctrl + left click (hold) + drag  [offer this for unibutton touchpad users]
- In addition to the above shortcuts, the toolbar across the top should be functional. Right now it just displays tooltips. It should override the controls above, so if I click the “pan” button, left click and drag will pan. If I then click the “zoom” button, left click and drag will zoom. If I then click the “brightness/contrast” button, left click and drag will change the windowing / brightness & contrast.
- A new button should be added to reset the review to the default view.
- The invert button should be next to the zoom, window, pan, and reset button in the center rather than aligned to the right. Multiple participants didn’t find it.
- The tooltip labels should be updated according to the new controls above.

## Generating a PDF Report

### 1. No issues locating button to generate / download report

Despite our concerns about the placement of the button to generate the report and the icon used, no testers had issues locating the button and accessing the report.

No recommendations at this time.

### 2. Report intermittently very slow to generate

For Participant #1,this took over 30 seconds as documented by video timestamps.

#### Recommendations:

Do not recommend investing additional time into feature due to item #3 below.

### 3. Testers noted report as implemented would not fit into their workflows.

Three of the testers accessed and examined the report. None of the three seemed to feel it was useful as-is. Participants #1 and #3 noted that they generally create their radiology reading reports using PowerScribe, and if the content from the COVID-Net PDF report could be automatically included in the same report their PowerScribe submits their voice capture data to, it had potential to be helpful.

Participant #2 raised concerns that the report as-is would not be helpful for a clinician because it was missing too many details - line and tube positions, complicating factors (plural effusion, thorax infection, trauma, etc), and other findings. She felt it would be more useful for research in its current format.

#### Recommendations:

- Investigate potential to submit generated report into the main report generation workflow radiologists are using with PowerScribe. Will require further interviews / research with radiologists to identify tools / clients being used, and research around the tools to see if a plugin system / API format is support for external tools to submit data into radiological reports.
- Further development of this feature is probably not worth the investment unless a user population who would be able to make use of the output can be identified.

# Raw Notes

## Participant #1
* 20 July 2021
* The screen share is delayed until around the 07:15 mark.

### Overall feedback
* Liked the display, thought it was easy to understand and user friendly.
* It was visual so we radiologists like things that are visual.
* COVID-Net only lets you search by MRN. Searching by date and name are both good options to have ideally.
* Did not feel lost or confused.
* It would be nice to be able to have multiple images up at one time. E.g. to move from Feb 1 to July 15 etc at one time. That would be helpful.
* I noticed this uses just one image, the PA, not using the lateral at all. The analysis is just happening on one image. Wanted to know which types of images would be compatible.

### Task 1: Create a New Analysis (starts 07:31)
* Similar confusion between past analysis vs create analysis
* When submitting a new analysis and you hit analyze, the checks inside the selected scan checkboxes go blank, it can be a little confusing.

### Task 2: Look Up Existing Analysis (starts 09:30)
* When there is a partial MRN number, the list is blank and it appears no results
* Manually scanned list for date and found it. 
* Could tell the predictive analysis believes a different infectious pneumonia than COVID. Was able to understand the predictions clearly.
* Tester believed pretty straightforward
* Querying by MRN question: her experience with PACS, when you have numbers with lots of zeros, it is easy to confuse numbers and pull up the wrong patient. Sometimes it is easier to search by name. So having both options is sometimes better, to have either the name or the MRN number.
* Did not know what “comparative analysis” was referring to
* Asking about comparative analysis: information is displayed in a very user friendly way so it makes it easy to compare data.

### Task 3: Retrospective Analysis (starts 18:30)
* For first retrospective, tester entered the wrong MRN, so she couldn’t find the correct date needed for the task. Took a while to discover this.
* Patient names are not in previous analysis list
* Once had the correct MRN, found the right date.
* For the second scenario, we asked the tester to create an analysis on the most recent scans. It was noted that the scans on the series/scan selection screen under create new analysis are not in reverse chronological order. The order seems random.
* Feedback on ability to complete task in UI: This is very straightforward

### Task 4: Image Viewer (starts 28:00)
* Ordering analyses from most recent to least recent appeared to be intuitive for tester
* No issues finding image viewer via View button
* Major confusion around how to get the windowing to work… read tooltip, accessed tooltip with no issue, did not understand where to drag to get windowing to work. 
* After verbal explanation, could manipulate windowing with vertical drag.
* Wasn’t too concerned about the windowing difficulty - said once you learn it, you learn it.
* She wanted the option to view the image instead of having the data overlay. There’s too much stuff covering the image. Admin proposed trying out the hide button. “ Oh yeah, that’s much better - perfect”
* Would she like to know percentages before or after inspection? Having the information before will bias the image interpretation, so I would prefer to come up with an interpretation, then use this tool to see if it agrees with my thinking.
* If COVID-Net result conflicted with your analysis? What would you do? I would do a CT scan.
* Does this fulfill day to day needs in viewing scans, if not what capabilities would it need? Seems pretty good.
* How would an AI tool factor into your decision making process? I think it would be important to use the system on more straightforward cases, do what we talked about where you start with the interpretation and take a look at COVID-19 to see what it thinks. If you are uncertain, you could use it to guide decision making (e.g. order a diff scan.)

### Task 5: Generate PDF Report (36:30)
* Admin directed her to where the PDF report download was so unclear if she could have found it independently or not.
* PDF generation took 37:10 - 37:44 - so over 30 seconds. Noticeable delay, impacted workflow.
* Tester examined the report layout. 
* Did not notice second page with scan right away.
* Is PDF output useful in a real world context? No. From a radiologist’s perspective… I’m not sure. I don’t know what the format would be, but what we would use more would be something we could integrate with our powerscribe voice recognition software. That would be helpful, if we could put this into that. We use it for other things, we have templates for OB ultrasound… numeric heavy, so there are ways to take data from the images that goes directly into our voice recognition software, so it can be included in our report.

## Participant #2
* 21 July 2021
* This user had a much smaller screen resolution than other participants.

### Overall feedback

Seemed intuitive. I didn’t know anything about it going into it. Seems as if you used it regularly you wouldn’t have issues. Only issue that stands out was the time it takes [to run the analysis.]

Having to put in the MRN - it would be nice if when you already have the image up, can right click and send to COVID-Net for analysis. Instead of having to start with COVID-Net, search for MRN, and send to analysis that way.

How would this impact your day to day functions? Too slow.

Biggest issues are amount of time, not integrated into her current workflow. If I could send all of the images in my inbox in one click to COVID-Net, and when it’s ready I can come back and they’re right there, that would be ideal. If they all go right away to the AI instead of having to manually submit, so they are already interpreted. It should be an automated workflow ideally.

### Task 1: Create a New Analysis (starts 03:35)
* Patient names are not in previous analysis list
* Again, confusion between new analysis creation vs looking up a past analysis.
* Had to be walked through create analysis process.
* Had to scroll up pretty far to access button to submit analysis. Might be better to have a scroll down persistent bar on the top with that button.

### Task 2: Look Up Existing Analysis (starts 11:50)
* Copy/paste error to start, no results. (no partial result hits)
* No issue locating analyses from date in list, no issue determining predictive analysis
* Two analyses for the same image listed separately (this was pointed out but not noted in other tests) She didn’t understand why.
* Feedback: did not know what was meant by “comparative analysis.” 
* Some comments about trying to understand workflow of using this tool with other tools she uses (eg PACS)

### Task 3: Retrospective Analysis (starts 24:45)
* Again confusion over create analysis vs viewing previous
* Seemed to get used to the process over the 3 scenarios in this task.
* Feedback: took a bit of time (the analysis to finish) - if it could be sped up, that would be helpful. 

### Task 4: Image Viewer (starts 33:30)
* She is on a Mac - windowing difficult
* Hide button wasn’t noticed right away but liked it when it was pointed out
* Had no issue expanding metadata to access it for readout when asked while it was hidden
* Seemed to feel it was self explanatory overall
* Question about when to display predictive analysis - would prefer to see numbers *after* doing her own examination bc would not want to be influenced by the AI - would use the AI as a “second read”
* If the analysis conflicted with her diagnosis, she’d look at the image again and review them… review history of the patient. Don’t know if the AI incorporates patient history into the analysis. Might recommend another imaging modality - like a CT. 
* More questions about how this would work “on the fly” in real life - I would have to send this in for analysis and it would come back? 
* In its current state, wouldn’t think this was useful unless I wasn’t sure. I might send a few, but for the most part a radiologist - it’s almost instantaneous, your diagnosis. Especially as you become more experienced. So this is too slow in its current state, to be helpful.  
* Maybe I would use this for something a bit more challenging.
* I wouldn’t use this to make a diagnosis, but maybe to confirm. Most likely in difficult cases. I don’t think I would need help for straightforward cases.

### Task 5: Generate PDF Report (43:00)
* Had no issues finding PDF report generation button from the viewer, but did not start at dashboard.
* Loaded much more quickly than in test with Participant #1
* Tester question: What is this PDF used for? This is for research? This is not a report that would go to a clinician, right? This would be useful for research I suppose, however, there are so many things missing in the report about everything else that is important. Such as the position of the lines and tubes, complicating factors in this COVID patient (plural effusions, complications of COVID, superimposed infection in throax, trauma, other findings on x-ray aside from COVID). For research purposes, if you’re just trying to analyze this - yeh, it’s useful.

## Participant #3
* 20 July 2021

### Overall Feedback
Insightful info around 6:30: where do you typically get MRNs from? Usually on the electronic medical record. But usually he is looking at picture on PACS and PACS picture already has the MRN. Predominantly works off PACS - in PACS system there is a giant work queue, list of names and MRNs, just like an email queue. Queue of patients that need to be read from X-Rays. For this work reads oldest to newest. Not typical for him to look someone up by MRN, typical to hit that patient inside the queue. Only exception is if clinician calls, provides MRN, and asks for a re-read. (Has worked this way at the 3-4 hospitals he has worked at.)

- Would like ability to search for patient name as well as MRN. 
- The hospital he works at doesn’t use anything extra on top of this image viewing workflow / tools. They wouldn’t typically fire up a separate tool like COVID-Net outside of their usual PACS connected tools.

### Task 1: Create a New Analysis (starts 02:22)
- Right away pastes patient MRN into past predictive analyses filter search box instead of
- Suggestion: study date should always been listed in date order newest to oldest
- To create new analysis, opens up viewer for past analysis assuming running analysis is started from inside the scans
- Likes to double-click date of patients study to be able to open it up
- Confused because interpreted past predictive analysis list of PACS results rather than predictive analysis
- Image selection for create analysis didn’t seem to cause confusion.

### Task 2: Look Up Existing Analysis (starts 08:33)
- No issue finding it (manually scans for dates)
- No issue figuring out analysis results
- “Once I understood this is a list of already-performed analyses, it makes more sense to me”

### Task 3: Retrospective Analysis (starts 12:00)
- Forgot about the create vs past analyses again, caught himself
- Recommends create analysis as the default screen
- For second patient in list of 3 for this task (DAI#000927), the list of studies were not in chronological order. He advised they should be in reverse chrono:

![screenshot](images/2021aug-uxtest-03.png)

- Commented on how the link between the selected study on the left and the series listing on the right is too loose, for studies that have the same # of series and same names it wasn’t clear as he selected different studies that his selections were changing anything:

![screenshot](images/2021aug-uxtest-04.png)

### Task 4: Image Viewer (starts 16:00)
- No issue accessing via view button
- No mouse, trackpad. Was able to zoom in and out (on a MacBook with Chrome.) 
- Struggled with windowing. 
- Here is how he expected windowing: right-click button and drag. Everyone does a little different. Some do two clicks and drag. Thought button was modal. Right click and drag is most common for window width.
- “There is no such thing as an optimal number, no science to it, just do it until you see it” wrt figuring out what windowing level to set
- Asked about on-screen slider - would be too weird. No applications they use work that way. Most places mouse command, click then right or left click. Usually gives window width and length as you move it… change the values as you change it. No radiologist cares about the numbers that much though.

### Task 5: Generate PDF Report (36:30)
- No issue locating PDF report button
- Very rarely would he ever have to do a PDF download of an image, just always on PACS. They don’t have to generate reports like this.
- Dictate a chest xray and a report…. That report automatically gets sent to clinician and sometimes get sent to other clinicians. Use a voice-dictated system… only use voice-dictation systems now. Special terminal…. Two vertical tall high-res monitors (not touch screens) for viewing, and horizontal monitor on left for dictation / report writing.
- Uses dictaphone connected via USB for voice dictation. PowerScribe is the name of the software. The power mic starts dictating into a program called PowerScribe. PowerScribe is directly connected to the PACS station. Usually what happens… on his PACS viewer there is a dictate button right next to the image being viewed, and it will link his dictation to the study and save it out, creates a document that is sent to the clinician. Not embedded into the DICOM, exists in a separate space than the image. The PDF is basically his report, it’s just that instead of downloading as a PDF, it gets pushed automatically to who needs it. Often the clinicians don’t even see the images.

## Participant #4
* 19 July 2021
* This test had a network issue around the 25 min mark and the admin dropped and had to come back.
* Tester had thought this session was for training, and not a usability test.
* Tester was interested to know about the results of the test.

### Task 1: Create a New Analysis (starts 03:00 video 1)

* Was used to a “Search PACS” workflow, and was looking for a  “Search PACS” button or area 
* Looked for patient name manually, using page selector, searching previous analyses rather than creating a new analysis
* Could not figure out how to submit for a new analysis - tried to submit from analysis via the viewer accessed from previously-run analyses
* Interactions with “Create Analysis” view starts at 11:19 in video 1

### Task 2: Look Up Existing Analysis (starts 13:15 video 1)

#### Clinical (starts 13:15 video 1)

* Tester attempted search for DAI000927 with string “DAI 000927” and received 0 results in the “Past predictive analysis” search box
* Reverts to manually scanning lists and paging through results, found it manually

#### Research (starts 116:50 video 1)

* Had issues again searching so scanned manually.
* Doesn’t receive partial hits… DAI00092…. All the way up to there 0 results, then when 7 is typed, it didn’t show up. Tester expected results along the way and assumed as he typed, because it was empty there were no results.

### Task 3: Retrospective Analysis (starts 21:00 video 1)

* Had issues again searching so scanned manually.
* Type DAI00929 with only two 00 and no results, correct MRN was DAI000290
* Admin corrected him and found it
* No issues finding analysis from a specific date when looking at old analyses
* No issues understanding COVID-Net predictions
* [ Call drop after 1st pt record, Reconnected in video 2]
* Struggled to find scans with correct date - misunderstood the test script though so not UI issue

### Task 4: Image Viewer (starts 11:15 video 2)
* No issues zooming
* No issues locating patient metadata, found it readable
* Brightness… clicked on brightness icon, tried to scroll to change it, didn’t work, it zoomed. Then tried listed kb shortcut, did not seem to work. He did understand how to hover to get tooltips so the tooltip acquisition was sound. He struggled with the windowing controls though.
* He did not know what LMB meant in the tooltip for brightness.
* He was using a Mac so that ended up being the issue.
* He ended up getting the contrast to change a little bit but was not sure how he did it. 
* He finally figured it out - press ctrl, and drag horizontal. 
* Got contrast stuck with image at pure white…. Might be good to have a reset button in case it gets stuck.

### Task 5: Generate PDF Report
* Did not try this task.

