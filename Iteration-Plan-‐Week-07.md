<html>
<body>
<!--StartFragment--><h1 data-start="116" data-end="145"><strong data-start="118" data-end="145">Iteration Plan – Week 7</strong></h1>
<p data-start="147" data-end="335"><strong data-start="147" data-end="159">Project:</strong> RehabEdge – Remote Physical Therapy with Edge AI<br data-start="208" data-end="211">
<strong data-start="211" data-end="230">Main Wiki Page:</strong> <a data-start="231" data-end="276" rel="noopener" target="_new" class="decorated-link" href="https://github.com/Sidduri2025/RehabEdge/wiki">https://github.com/Sidduri2025/RehabEdge/wiki<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-gvfid0kn.svg#304883" fill="currentColor"></use></svg></span></a><br data-start="276" data-end="279">
<strong data-start="279" data-end="303">Iteration Plan Link:</strong> <em data-start="304" data-end="333">(Add link here if required)</em></p>
<hr data-start="337" data-end="340">
<h2 data-start="342" data-end="418"><strong data-start="345" data-end="418">1. What tasks from the previous iteration plan did not get completed?</strong></h2>
<p data-start="420" data-end="502">The following tasks from Week 6 were partially completed and require continuation:</p>
<ul data-start="504" data-end="799">
<li data-start="504" data-end="579">
<p data-start="506" data-end="579">Therapy module activity logic (only static layouts completed in Week 6)</p>
</li>
<li data-start="580" data-end="619">
<p data-start="582" data-end="619">Backend session logging integration</p>
</li>
<li data-start="620" data-end="670">
<p data-start="622" data-end="670">Aggregated progress logic for doctor dashboard</p>
</li>
<li data-start="671" data-end="732">
<p data-start="673" data-end="732">Reminders backend refinements (advanced scheduling logic)</p>
</li>
<li data-start="733" data-end="799">
<p data-start="735" data-end="799">Appointments filtering enhancements (upcoming/past separation)</p>
</li>
</ul>
<hr data-start="801" data-end="804">
<h2 data-start="806" data-end="847"><strong data-start="809" data-end="847">2. Why did they not get completed?</strong></h2>
<p data-start="849" data-end="877">Week 6 focused primarily on:</p>
<ul data-start="879" data-end="967">
<li data-start="879" data-end="910">
<p data-start="881" data-end="910">UI structure implementation</p>
</li>
<li data-start="911" data-end="935">
<p data-start="913" data-end="935">Layout stabilization</p>
</li>
<li data-start="936" data-end="967">
<p data-start="938" data-end="967">Basic activity logic wiring</p>
</li>
</ul>
<p data-start="969" data-end="997">More advanced tasks such as:</p>
<ul data-start="999" data-end="1117">
<li data-start="999" data-end="1027">
<p data-start="1001" data-end="1027">Therapy session tracking</p>
</li>
<li data-start="1028" data-end="1050">
<p data-start="1030" data-end="1050">Camera integration</p>
</li>
<li data-start="1051" data-end="1086">
<p data-start="1053" data-end="1086">Session logging and aggregation</p>
</li>
<li data-start="1087" data-end="1117">
<p data-start="1089" data-end="1117">Doctor analytics dashboard</p>
</li>
</ul>
<p data-start="1119" data-end="1235">required deeper backend integration and extended development time. These tasks were intentionally scoped for Week 7.</p>
<hr data-start="1237" data-end="1240">
<h2 data-start="1242" data-end="1332"><strong data-start="1245" data-end="1332">3. Which tasks from the previous iteration plan will you move to this current plan?</strong></h2>
<p data-start="1334" data-end="1392">The following tasks are being carried forward into Week 7:</p>
<ul data-start="1394" data-end="1607">
<li data-start="1394" data-end="1472">
<p data-start="1396" data-end="1472">Converting Therapy module from static screens to fully functional workflow</p>
</li>
<li data-start="1473" data-end="1517">
<p data-start="1475" data-end="1517">Implementing session log API integration</p>
</li>
<li data-start="1518" data-end="1560">
<p data-start="1520" data-end="1560">Aggregated weekly progress computation</p>
</li>
<li data-start="1561" data-end="1607">
<p data-start="1563" data-end="1607">Doctor session history view with filtering</p>
</li>
</ul>
<hr data-start="1609" data-end="1612">
<h2 data-start="1614" data-end="1672"><strong data-start="1617" data-end="1672">4. Tasks Planned for the Current Iteration (Week 7)</strong></h2>
<p data-start="1674" data-end="1707"><strong data-start="1674" data-end="1707">Focus Areas (Aligned to SRS):</strong></p>
<ul data-start="1709" data-end="1824">
<li data-start="1709" data-end="1727">
<p data-start="1711" data-end="1727">Camera Capture</p>
</li>
<li data-start="1728" data-end="1756">
<p data-start="1730" data-end="1756">Exercise History Logging</p>
</li>
<li data-start="1757" data-end="1794">
<p data-start="1759" data-end="1794">Doctor Dashboard Therapy Progress</p>
</li>
<li data-start="1795" data-end="1824">
<p data-start="1797" data-end="1824">Profile Photo Enhancement</p>
</li>
</ul>
<hr data-start="1826" data-end="1829">
<h2 data-start="1831" data-end="1891"><strong data-start="1834" data-end="1891">5. Assignment of Tasks and Verification Plan (Week 7)</strong></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Student | Task | Verification
-- | -- | --
Jhansi Akshara | Implement profile photo feature (camera/gallery selection, backend upload, local caching, avatar rendering across app). | Demo on Android 10+. Permission handling works. Photo persists after app relaunch. Backend refetch confirms same URL. Error states handled (denied permission, no internet).
Praneetha Reddy Lakkam | Convert Therapy module into working activities: exercise list load, start session, timer, reps/sets input, end session, create session log API call, summary screen. | Navigation flow works (Home → List → Detail → Session → Summary). Timer captures correct duration. Session log created successfully. Empty/loading/error states implemented.
Chaithanya | Build Camera capture module using CameraX: preview, permission handling, start/stop session metadata capture, posture score placeholder hook, return result to Therapy flow. | Runs on Android 10+ without crash. Permission flow correct. Camera preview stable. Start/Stop returns session metadata. Therapy receives camera result successfully.
Vaishnavi Sidduri | Implement backend session APIs and Doctor portal progress pages. APIs: POST /sessions, GET /patients/:id/sessions, GET /patients/:id/progress. Web: session table, weekly chart, adherence summary. | Doctor can view patient session history. Pagination and date filtering works. Weekly aggregation accurate. Handles empty session case gracefully. API schema consistent.

</div></div>
<hr data-start="3418" data-end="3421">
<h2 data-start="3423" data-end="3480"><strong data-start="3426" data-end="3480">6. Concrete Plan for Demonstrating Task Completion</strong></h2>
<h3 data-start="3482" data-end="3524"><strong data-start="3486" data-end="3524">A live demonstration will include:</strong></h3>
<h3 data-start="3526" data-end="3545"><strong data-start="3530" data-end="3545">Mobile Demo</strong></h3>
<ul data-start="3546" data-end="3811">
<li data-start="3546" data-end="3606">
<p data-start="3548" data-end="3606">Profile photo upload and persistence across app sessions</p>
</li>
<li data-start="3607" data-end="3739">
<p data-start="3609" data-end="3641">Functional therapy session flow:</p>
<ul data-start="3644" data-end="3739">
<li data-start="3644" data-end="3661">
<p data-start="3646" data-end="3661">Load exercise</p>
</li>
<li data-start="3664" data-end="3681">
<p data-start="3666" data-end="3681">Start session</p>
</li>
<li data-start="3684" data-end="3700">
<p data-start="3686" data-end="3700">Timer + reps</p>
</li>
<li data-start="3703" data-end="3718">
<p data-start="3705" data-end="3718">End session</p>
</li>
<li data-start="3721" data-end="3739">
<p data-start="3723" data-end="3739">Summary screen</p>
</li>
</ul>
</li>
<li data-start="3740" data-end="3811">
<p data-start="3742" data-end="3811">Camera preview and metadata capture integrated with therapy session</p>
</li>
</ul>
<hr data-start="3813" data-end="3816">
<h3 data-start="3818" data-end="3838"><strong data-start="3822" data-end="3838">Backend Demo</strong></h3>
<ul data-start="3839" data-end="3969">
<li data-start="3839" data-end="3883">
<p data-start="3841" data-end="3883">Session log created via <code data-start="3865" data-end="3881">POST /sessions</code></p>
</li>
<li data-start="3884" data-end="3932">
<p data-start="3886" data-end="3932">Session history retrieved via <code data-start="3916" data-end="3921">GET</code> endpoint</p>
</li>
<li data-start="3933" data-end="3969">
<p data-start="3935" data-end="3969">Weekly aggregated data displayed</p>
</li>
</ul>
<hr data-start="3971" data-end="3974">
<h3 data-start="3976" data-end="4006"><strong data-start="3980" data-end="4006">Doctor Web Portal Demo</strong></h3>
<ul data-start="4007" data-end="4129">
<li data-start="4007" data-end="4046">
<p data-start="4009" data-end="4046">Open patient → view session history</p>
</li>
<li data-start="4047" data-end="4068">
<p data-start="4049" data-end="4068">Apply date filter</p>
</li>
<li data-start="4069" data-end="4099">
<p data-start="4071" data-end="4099">Display weekly trend chart</p>
</li>
<li data-start="4100" data-end="4129">
<p data-start="4102" data-end="4129">Show adherence percentage</p>
</li>
</ul>
<hr data-start="4131" data-end="4134">
<h3 data-start="4136" data-end="4166"><strong data-start="4140" data-end="4166">Verification Artifacts</strong></h3>
<ul data-start="4167" data-end="4327">
<li data-start="4167" data-end="4213">
<p data-start="4169" data-end="4213">GitHub commit history reviewed per student</p>
</li>
<li data-start="4214" data-end="4244">
<p data-start="4216" data-end="4244">API response samples shown</p>
</li>
<li data-start="4245" data-end="4282">
<p data-start="4247" data-end="4282">UI walkthrough recorded if needed</p>
</li>
<li data-start="4283" data-end="4327">
<p data-start="4285" data-end="4327">Basic unit testing for backend endpoints</p></li></ul><!--EndFragment-->
</body>
</html>