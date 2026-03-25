<html>
<body>
<!--StartFragment--><h1 data-section-id="1dzoc4t" data-start="95" data-end="127"><span role="text"><strong data-start="97" data-end="125">Iteration Plan – Week 11</strong></span></h1>
<p data-start="128" data-end="191"><strong data-start="128" data-end="140">Project:</strong> RehabEdge – Remote Physical Therapy with Edge AI</p>
<hr data-start="193" data-end="196">
<h2 data-section-id="z9p1nw" data-start="198" data-end="274"><span role="text"><strong data-start="201" data-end="274">1. What tasks from the previous iteration plan did not get completed?</strong></span></h2>
<p data-start="276" data-end="359">The following tasks from Week 10 were partially completed and require continuation:</p>
<ul data-start="361" data-end="622">
<li data-section-id="1sg0xp" data-start="361" data-end="428">
Fine-tuning arm exercise posture detection using pose landmarks
</li>
<li data-section-id="10qvsqe" data-start="429" data-end="499">
Enhancing therapy plan APIs with better validation and performance
</li>
<li data-section-id="dcmjhq" data-start="500" data-end="556">
Improving therapy session data storage for analytics
</li>
<li data-section-id="zha675" data-start="557" data-end="622">
UI refinements in therapy plan and exercise execution screens
</li>
</ul>
<hr data-start="624" data-end="627">
<h2 data-section-id="qr0siv" data-start="629" data-end="670"><span role="text"><strong data-start="632" data-end="670">2. Why did they not get completed?</strong></span></h2>
<p data-start="672" data-end="773">Week 10 primarily focused on implementing core therapy plan assignment and pose detection, including:</p>
<ul data-start="775" data-end="974">
<li data-section-id="u2ebcq" data-start="775" data-end="824">
Therapy plan creation and assignment workflow
</li>
<li data-section-id="7ekpmi" data-start="825" data-end="870">
Prisma schema design for therapy planning
</li>
<li data-section-id="1q3tg2d" data-start="871" data-end="939">
Initial pose detection integration (BlazePose / Pose Landmarker)
</li>
<li data-section-id="9bk0lc" data-start="940" data-end="974">
Basic therapy session tracking
</li>
</ul>
<p data-start="976" data-end="1002">Advanced features such as:</p>
<ul data-start="1004" data-end="1110">
<li data-section-id="1y0h9c3" data-start="1004" data-end="1034">
Posture scoring algorithms
</li>
<li data-section-id="166j2gl" data-start="1035" data-end="1073">
Notification systems for reminders
</li>
<li data-section-id="1xxecv2" data-start="1074" data-end="1110">
Structured reporting for doctors
</li>
</ul>
<p data-start="1112" data-end="1238">Required additional backend logic, integration with external services, and data modeling, so they are scheduled for Week 11.</p>
<hr data-start="1240" data-end="1243">
<h2 data-section-id="1s2bdyt" data-start="1245" data-end="1335"><span role="text"><strong data-start="1248" data-end="1335">3. Which tasks from the previous iteration plan will you move to this current plan?</strong></span></h2>
<p data-start="1337" data-end="1396">The following tasks are being carried forward into Week 11:</p>
<ul data-start="1398" data-end="1598">
<li data-section-id="n801xt" data-start="1398" data-end="1452">
Improving posture detection accuracy and stability
</li>
<li data-section-id="zfgc59" data-start="1453" data-end="1500">
Enhancing backend APIs for therapy sessions
</li>
<li data-section-id="f6w6nx" data-start="1501" data-end="1547">
Refining therapy workflow UI and usability
</li>
<li data-section-id="1r15auu" data-start="1548" data-end="1598">
Strengthening therapy analytics data structure
</li>
</ul>
<hr data-start="1600" data-end="1603">
<h2 data-section-id="4t51do" data-start="1605" data-end="1664"><span role="text"><strong data-start="1608" data-end="1664">4. Tasks Planned for the Current Iteration (Week 11)</strong></span></h2>
<h3 data-section-id="37n1my" data-start="1666" data-end="1702"><span role="text"><strong data-start="1670" data-end="1702">Focus Areas (Aligned to SRS)</strong></span></h3>
<ul data-start="1704" data-end="1944">
<li data-section-id="75cbzp" data-start="1704" data-end="1740">
Posture Detection Scoring System
</li>
<li data-section-id="18h18pi" data-start="1741" data-end="1793">
Firebase Cloud Messaging (FCM) for Notifications
</li>
<li data-section-id="1aclynr" data-start="1794" data-end="1849">
Notification Backend (Manual &amp; Automated Reminders)
</li>
<li data-section-id="16ly8gn" data-start="1850" data-end="1899">
Weekly Report Generation for Doctor Dashboard
</li>
<li data-section-id="kgqrgk" data-start="1900" data-end="1944">
Backend Schema Enhancements using Prisma
</li>
</ul>
<hr data-start="1946" data-end="1949">
<h2 data-section-id="1trffly" data-start="1951" data-end="2012"><span role="text"><strong data-start="1954" data-end="2012">5. Assignment of Tasks and Verification Plan (Week 11)</strong></span></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Student | Task | Verification
-- | -- | --
Jhansi Akshara | Develop UI for posture score display and weekly report visualization in doctor web app and patient app | Posture score visible after session. Weekly report UI shows charts/summary. Handles loading and empty states properly
Vaishnavi Sidduri | Implement backend logic for posture score calculation, FCM integration, and reminder scheduling APIs (manual + automatic) | Posture score correctly calculated and stored. Notifications triggered via API and scheduler. APIs tested in Postman
Chaithanya | Extend Prisma schema for posture scores, notifications, and reports including models for SessionScore, Notification, and WeeklyReport | Prisma migrations run successfully. Data stored correctly. Relations between sessions, patients, and reports verified
Praneetha Reddy Lakkam | Integrate posture scoring with pose detection output and generate structured session data for reports | Posture score updates based on landmarks. Session data includes accuracy %, timestamps, and exercise metrics

</div></div>
<hr data-start="3424" data-end="3427">
<h2 data-section-id="15hgspi" data-start="3429" data-end="3486"><span role="text"><strong data-start="3432" data-end="3486">6. Concrete Plan for Demonstrating Task Completion</strong></span></h2>
<h3 data-section-id="3c42pc" data-start="3488" data-end="3514"><span role="text"><strong data-start="3492" data-end="3514">Doctor Portal Demo</strong></span></h3>
<ul data-start="3515" data-end="3680">
<li data-section-id="11teyoo" data-start="3515" data-end="3565">
Doctor logs in and views patient weekly report
</li>
<li data-section-id="1gcolot" data-start="3566" data-end="3631">
Report includes posture scores, session summaries, and trends
</li>
<li data-section-id="188j943" data-start="3632" data-end="3680">
Visual charts or summaries displayed clearly
</li>
</ul>
<h3 data-section-id="vqe0rb" data-start="3682" data-end="3713"><span role="text"><strong data-start="3686" data-end="3713">Patient Mobile App Demo</strong></span></h3>
<ul data-start="3714" data-end="3895">
<li data-section-id="1l1t8i3" data-start="3714" data-end="3733">
Patient logs in
</li>
<li data-section-id="zw27f1" data-start="3734" data-end="3765">
Assigned therapy plan loads
</li>
<li data-section-id="1p99v3j" data-start="3766" data-end="3795">
Patient performs exercise
</li>
<li data-section-id="ve5h0b" data-start="3796" data-end="3837">
Posture score displayed after session
</li>
<li data-section-id="1kwa487" data-start="3838" data-end="3895">
Receives notification reminders (manual or scheduled)
</li>
</ul>
<h3 data-section-id="1xnrhlt" data-start="3897" data-end="3917"><span role="text"><strong data-start="3901" data-end="3917">Backend Demo</strong></span></h3>
<ul data-start="3918" data-end="4108">
<li data-section-id="z8a7fn" data-start="3918" data-end="3964">
Posture score generated and stored via API
</li>
<li data-section-id="1r3wv5y" data-start="3965" data-end="4007">
Notification API triggers FCM messages
</li>
<li data-section-id="r17tbe" data-start="4008" data-end="4054">
Scheduled reminders executed automatically
</li>
<li data-section-id="d6342b" data-start="4055" data-end="4108">
Weekly report generated using stored session data
</li>
</ul>
<h3 data-section-id="1ccm291" data-start="4110" data-end="4147"><span role="text"><strong data-start="4114" data-end="4147">Pose Detection + Scoring Demo</strong></span></h3>
<ul data-start="4148" data-end="4281">
<li data-section-id="16ikxsg" data-start="4148" data-end="4176">
Camera captures exercise
</li>
<li data-section-id="5pumrz" data-start="4177" data-end="4199">
Landmarks detected
</li>
<li data-section-id="1gxc6wn" data-start="4200" data-end="4246">
Posture score calculated based on accuracy
</li>
<li data-section-id="100ex93" data-start="4247" data-end="4281">
Score stored with session data
</li>
</ul>
<hr data-start="4283" data-end="4286">
<h2 data-section-id="8zgt0o" data-start="4288" data-end="4320"><span role="text"><strong data-start="4291" data-end="4320">7. Verification Artifacts</strong></span></h2>
<ul data-start="4322" data-end="4546">
<li data-section-id="1pc4b4g" data-start="4322" data-end="4359">
GitHub commit history per student
</li>
<li data-section-id="1up7c5l" data-start="4360" data-end="4406">
API request/response screenshots (Postman)
</li>
<li data-section-id="1jfab9k" data-start="4407" data-end="4446">
Prisma migration and schema updates
</li>
<li data-section-id="qtnx33" data-start="4447" data-end="4477">
Firebase notification logs
</li>
<li data-section-id="j1mrti" data-start="4478" data-end="4509">
Weekly report sample output
</li>
<li data-section-id="96cpaa" data-start="4510" data-end="4546">
Pose detection + scoring preview</li></ul><!--EndFragment-->
</body>
</html>