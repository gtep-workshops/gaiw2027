---
layout: page
title: Submission
published: true
---

## Important Dates
* Submission Deadline: Jan 28, 2027 (AoE)
* Acceptance Notification: March 11, 2027
* Camera Ready: April 17, 2027
* AAMAS Conference: May 3 - May 7, 2027
* GAIW Workshop: May 3 or 4, 2027


## Submission Details
*Submission Link:* Authors should submit full papers electronically in PDF format. Please submit all papers through the OpenReview.

*NEW:* To encourage diversity and avoid hearing from the same people many times through the day the submission form will ask each paper to tentatively specify the presenting author. To decide acceptance between papers of similar quality we will prioritize the choice which will result in more unique speakers and fewer repeated speakers.

This year we are continuing to test a new review structure. To support efforts in advancing peer review, review information will be public after the review period is complete. Papers will receive standard reviews as usual and will additionally receive several "micro-reviews" which consider the paper summary provided in the structured abstract.

*Formatting Guidelines:* Please format papers according to the [AAMAS 2027 format](https://warwick.ac.uk/fac/sci/dcs/aamas2027/guidelines-and-policies/instructions/) with the following changes.

1. **IMPORTANT**: Papers are required to include a *structured abstract*. Use the following structure for your abstract. You will also provide this information on the submission page in OpenReview.

    ```
    \begin{abstract}
    %  (ideally 1-3 sentences per section)
    % Maximum of 500 characters per section for a total of less than 2500 characters.
    
    \noindent\textbf{Background:} 
    % Briefly describe the motivation for the presented work. The background should explain why the problem studied by the paper is worth attention.
    
    \noindent\textbf{Objectives and Research Questions:} 
    % Briefly discuss what specific questions around the described problem are being addressed by this work.
    
    \noindent\textbf{Methods:} 
    % Briefly describe the research methodology used in the paper: what kinds of theoretical results, simulation procedures, etc.
    
    \noindent\textbf{Results:} 
    % How have the methods informed about the described objectives?
    
    \noindent\textbf{Conclusions:}
    % Briefly describe at a high level what can be taken from this paper.
    
    \end{abstract}
    ```

2. Please replace the copyright block before the `\title` command with the following:

    ```
    \setcopyright{rightsretained}
    \acmConference[GAIW'27]{Appears at the 9th Games, Agents, and Incentives Workshop (GAIW-27). Held as part of the Workshops at the 26th International Conference on Autonomous Agents and Multiagent Systems.}{May 2027}{Hanoi, Vietnam}{Armstrong, Curry, Hosseini, Mattei, Obraztsova, Tsang, Wąs (Chairs)}
    \acmISBN{}
    ```

3. If using a version of the AAMAS format which contains it please remove (or comment out) the following command:

    ```
    \makeatletter
    \gdef\@copyrightpermission{
      \begin{minipage}{0.2\columnwidth}
       \href{https://creativecommons.org/licenses/by/4.0/}{\includegraphics[width=0.90\textwidth]{by}}
      \end{minipage}\hfill
      \begin{minipage}{0.8\columnwidth}
       \href{https://creativecommons.org/licenses/by/4.0/}{This work is licensed under a Creative Commons Attribution International 4.0 License.}
      \end{minipage}
      \vspace{5pt}
    }
    \makeatother
    ```

*Paper Length:* Papers can be at most 8 pages long in AAMAS format. Additional pages for may be used for references. **Supplemental material can be appended at the end of the paper. However, reviewers are instructed to make their evaluations based on the main submission, and are not obligated to consult the supplemental material.**

*Multiple Submission:* To widen participation and encourage discussion, there will be no formal publication of workshop proceedings. We will, however, post the accepted papers online to the benefit of the participants to the workshop. Therefore, submission of preliminary work and papers to be submitted or in preparation for submission to other major venues in the field are encouraged.

<!--
*Anonymity:* We leave the option up to submitters (except for in the case of resubmitted work below) as to whether or not to submit single- or double- anonymous. If you wish to submit single anonymous only (i.e., authors names are revealed), please leave your name(s) on the submission. However, the submission system will be set to not reveal authors information to reviewers within the system.
-->

*Past Submissions:* In order to strike a balance between new work and work that may have been presented but not widely seen we ask that if authors want to submit published work they do so non-anonymously and clearly indicate when and where the work was published. We will only accept work which has been published in the last calendar year (e.g., IJCAI 2026, NeurIPS 2026, AAAI 2027, and any conference held strictly after Jan 1, 2026).

*Best Presentation Award:* The organizing committee of GAIW will be giving two awards (first-place and runner up) for best paper presentations. The award criteria include the clarity of presentation, the level of engagement, the content, and discussion handling.

*Inquiries:* If you have any questions, direct them to alan.tsang@carleton.ca
