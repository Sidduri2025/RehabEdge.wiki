<html>
<body>
<!--StartFragment--><h1 data-section-id="1dzoc4t" data-start="76" data-end="108"><span role="text"><strong data-start="78" data-end="106">Iteration Plan – Week 11</strong></span></h1>
<p data-start="109" data-end="172"><strong data-start="109" data-end="121">Project:</strong> RehabEdge – Remote Physical Therapy with Edge AI</p>
<hr data-start="174" data-end="177">
<h2 data-section-id="z9p1nw" data-start="179" data-end="255"><span role="text"><strong data-start="182" data-end="255">1. What tasks from the previous iteration plan did not get completed?</strong></span></h2>
<p data-start="257" data-end="340">The following tasks from Week 10 were partially completed and require continuation:</p>
<ul data-start="342" data-end="603">
<li data-section-id="1sg0xp" data-start="342" data-end="409">
Fine-tuning arm exercise posture detection using pose landmarks
</li>
<li data-section-id="10qvsqe" data-start="410" data-end="480">
Enhancing therapy plan APIs with better validation and performance
</li>
<li data-section-id="dcmjhq" data-start="481" data-end="537">
Improving therapy session data storage for analytics
</li>
<li data-section-id="zha675" data-start="538" data-end="603">
UI refinements in therapy plan and exercise execution screens
</li>
</ul>
<hr data-start="605" data-end="608">
<h2 data-section-id="qr0siv" data-start="610" data-end="651"><span role="text"><strong data-start="613" data-end="651">2. Why did they not get completed?</strong></span></h2>
<p data-start="653" data-end="754">Week 10 primarily focused on implementing core therapy plan assignment and pose detection, including:</p>
<ul data-start="756" data-end="955">
<li data-section-id="u2ebcq" data-start="756" data-end="805">
Therapy plan creation and assignment workflow
</li>
<li data-section-id="7ekpmi" data-start="806" data-end="851">
Prisma schema design for therapy planning
</li>
<li data-section-id="1q3tg2d" data-start="852" data-end="920">
Initial pose detection integration (BlazePose / Pose Landmarker)
</li>
<li data-section-id="9bk0lc" data-start="921" data-end="955">
Basic therapy session tracking
</li>
</ul>
<p data-start="957" data-end="983">Advanced features such as:</p>
<ul data-start="985" data-end="1091">
<li data-section-id="1y0h9c3" data-start="985" data-end="1015">
Posture scoring algorithms
</li>
<li data-section-id="166j2gl" data-start="1016" data-end="1054">
Notification systems for reminders
</li>
<li data-section-id="1xxecv2" data-start="1055" data-end="1091">
Structured reporting for doctors
</li>
</ul>
<p data-start="1093" data-end="1219">Required additional backend logic, integration with external services, and data modeling, so they are scheduled for Week 11.</p>
<hr data-start="1221" data-end="1224">
<h2 data-section-id="1s2bdyt" data-start="1226" data-end="1316"><span role="text"><strong data-start="1229" data-end="1316">3. Which tasks from the previous iteration plan will you move to this current plan?</strong></span></h2>
<p data-start="1318" data-end="1377">The following tasks are being carried forward into Week 11:</p>
<ul data-start="1379" data-end="1579">
<li data-section-id="n801xt" data-start="1379" data-end="1433">
Improving posture detection accuracy and stability
</li>
<li data-section-id="zfgc59" data-start="1434" data-end="1481">
Enhancing backend APIs for therapy sessions
</li>
<li data-section-id="f6w6nx" data-start="1482" data-end="1528">
Refining therapy workflow UI and usability
</li>
<li data-section-id="1r15auu" data-start="1529" data-end="1579">
Strengthening therapy analytics data structure
</li>
</ul>
<hr data-start="1581" data-end="1584">
<h2 data-section-id="4t51do" data-start="1586" data-end="1645"><span role="text"><strong data-start="1589" data-end="1645">4. Tasks Planned for the Current Iteration (Week 11)</strong></span></h2>
<h3 data-section-id="37n1my" data-start="1647" data-end="1683"><span role="text"><strong data-start="1651" data-end="1683">Focus Areas (Aligned to SRS)</strong></span></h3>
<ul data-start="1685" data-end="1925">
<li data-section-id="75cbzp" data-start="1685" data-end="1721">
Posture Detection Scoring System
</li>
<li data-section-id="18h18pi" data-start="1722" data-end="1774">
Firebase Cloud Messaging (FCM) for Notifications
</li>
<li data-section-id="1aclynr" data-start="1775" data-end="1830">
Notification Backend (Manual &amp; Automated Reminders)
</li>
<li data-section-id="16ly8gn" data-start="1831" data-end="1880">
Weekly Report Generation for Doctor Dashboard
</li>
<li data-section-id="kgqrgk" data-start="1881" data-end="1925">
Backend Schema Enhancements using Prisma
</li>
</ul>
<hr data-start="1927" data-end="1930">
<h2 data-section-id="1trffly" data-start="1932" data-end="1993"><span role="text"><strong data-start="1935" data-end="1993">5. Assignment of Tasks and Verification Plan (Week 11)</strong></span></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Student | Task | Verification
-- | -- | --
Jhansi Akshara | Develop UI for posture score display and weekly report visualization in doctor web app and patient app | Posture score visible after session. Weekly report UI shows charts/summary. Handles loading and empty states properly
Vaishnavi Sidduri | Implement backend logic for posture score calculation, FCM integration, and reminder scheduling APIs (manual + automatic) | Posture score correctly calculated and stored. Notifications triggered via API and scheduler. APIs tested in Postman
Chaithanya | Extend Prisma schema for posture scores, notifications, and reports including models for SessionScore, Notification, and WeeklyReport | Prisma migrations run successfully. Data stored correctly. Relations between sessions, patients, and reports verified
Praneetha Reddy Lakkam | Integrate posture scoring with pose detection output and generate structured session data for reports | Posture score updates based on landmarks. Session data includes accuracy %, timestamps, and exercise metrics

</div></div>
<hr data-start="3100" data-end="3103">
<h2 data-section-id="15hgspi" data-start="3105" data-end="3162"><span role="text"><strong data-start="3108" data-end="3162">6. Concrete Plan for Demonstrating Task Completion</strong></span></h2>
<p data-start="3164" data-end="3198">A live demonstration will include:</p>
<h3 data-section-id="3c42pc" data-start="3200" data-end="3226"><span role="text"><strong data-start="3204" data-end="3226">Doctor Portal Demo</strong></span></h3>
<ul data-start="3227" data-end="3392">
<li data-section-id="11teyoo" data-start="3227" data-end="3277">
Doctor logs in and views patient weekly report
</li>
<li data-section-id="1gcolot" data-start="3278" data-end="3343">
Report includes posture scores, session summaries, and trends
</li>
<li data-section-id="188j943" data-start="3344" data-end="3392">
Visual charts or summaries displayed clearly
</li>
</ul>
<h3 data-section-id="vqe0rb" data-start="3394" data-end="3425"><span role="text"><strong data-start="3398" data-end="3425">Patient Mobile App Demo</strong></span></h3>
<ul data-start="3426" data-end="3555">
<li data-section-id="1p99v3j" data-start="3426" data-end="3455">
Patient performs exercise
</li>
<li data-section-id="ve5h0b" data-start="3456" data-end="3497">
Posture score displayed after session
</li>
<li data-section-id="1kwa487" data-start="3498" data-end="3555">
Receives notification reminders (manual or scheduled)
</li>
</ul>
<h3 data-section-id="1xnrhlt" data-start="3557" data-end="3577"><span role="text"><strong data-start="3561" data-end="3577">Backend Demo</strong></span></h3>
<ul data-start="3578" data-end="3768">
<li data-section-id="z8a7fn" data-start="3578" data-end="3624">
Posture score generated and stored via API
</li>
<li data-section-id="1r3wv5y" data-start="3625" data-end="3667">
Notification API triggers FCM messages
</li>
<li data-section-id="r17tbe" data-start="3668" data-end="3714">
Scheduled reminders executed automatically
</li>
<li data-section-id="d6342b" data-start="3715" data-end="3768">
Weekly report generated using stored session data
</li>
</ul>
<h3 data-section-id="1ccm291" data-start="3770" data-end="3807"><span role="text"><strong data-start="3774" data-end="3807">Pose Detection + Scoring Demo</strong></span></h3>
<ul data-start="3808" data-end="3941">
<li data-section-id="16ikxsg" data-start="3808" data-end="3836">
Camera captures exercise
</li>
<li data-section-id="5pumrz" data-start="3837" data-end="3859">
Landmarks detected
</li>
<li data-section-id="1gxc6wn" data-start="3860" data-end="3906">
Posture score calculated based on accuracy
</li>
<li data-section-id="100ex93" data-start="3907" data-end="3941">
Score stored with session data
</li>
</ul>
<hr data-start="3943" data-end="3946">
<h2 data-section-id="ws36b5" data-start="3948" data-end="3977"><span role="text"><strong data-start="3951" data-end="3977">Verification Artifacts</strong></span></h2>
<ul data-start="3979" data-end="4203">
<li data-section-id="1pc4b4g" data-start="3979" data-end="4016">
GitHub commit history per student
</li>
<li data-section-id="1up7c5l" data-start="4017" data-end="4063">
API request/response screenshots (Postman)
</li>
<li data-section-id="1jfab9k" data-start="4064" data-end="4103">
Prisma migration and schema updates
</li>
<li data-section-id="qtnx33" data-start="4104" data-end="4134">
Firebase notification logs
</li>
<li data-section-id="j1mrti" data-start="4135" data-end="4166">
Weekly report sample output
</li>
<li data-section-id="96cpaa" data-start="4167" data-end="4203">
Pose detection + scoring preview</li></ul><!--EndFragment-->
</body>
</html>