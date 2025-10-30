<html>
<body>
<!--StartFragment--><h1 data-start="202" data-end="213">Seed Data</h1>
<h2 data-start="215" data-end="266">Wiki Integration: Functional Requirements List</h2>
<p data-start="267" data-end="399"><a data-start="267" data-end="399" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List(Iteration2)">Functional Requirements List (Iteration 2)<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<p data-start="401" data-end="485"><strong data-start="401" data-end="419">Project Title:</strong> <em data-start="420" data-end="483">RehabEdge – Remote Physical Therapy with Edge AI (Group – 04)</em></p>
<hr data-start="487" data-end="490">
<h2 data-start="492" data-end="503">Overview</h2>
<p data-start="504" data-end="868">The <strong data-start="508" data-end="521">RehabEdge</strong> system supports doctors and patients through remote therapy, exercise monitoring, and AI-based posture analysis.<br data-start="634" data-end="637">
To safely test these features, a complete set of seed data has been created.<br data-start="713" data-end="716">
This data simulates real-world scenarios such as user accounts, exercise plans, session logs, and AI reports — without using any production information.</p>
<hr data-start="870" data-end="873">
<h2 data-start="875" data-end="893">Database Schema</h2>
<p data-start="895" data-end="966">From the Functional Requirements List, the key entities identified are:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Entity | Purpose
-- | --
UserCredentials | Stores encrypted login credentials for all users
Doctor | Stores doctor profiles, specialization, and availability
Patient | Stores patient profiles, contact details, and assigned doctor
Exercise | Stores exercise catalog and AI model references
PatientExercisePlan | Defines personalized plans (Doctor–Patient–Exercise link)
Session | Records session details and metadata
Notification | Stores reminders and alerts for patients
Report | Stores generated progress reports
DataStorage | Stores system backup metadata

</div></div>
<hr data-start="1634" data-end="1637">
<h2 data-start="1639" data-end="1656">Seed Data File</h2>
<ul data-start="1658" data-end="1855">
<li data-start="1658" data-end="1702">
<p data-start="1660" data-end="1702"><strong data-start="1660" data-end="1674">File name:</strong> <code data-start="1675" data-end="1700">seed_data_RehabEdge.sql</code></p>
</li>
<li data-start="1703" data-end="1855">
<p data-start="1705" data-end="1855"><strong data-start="1705" data-end="1732">Location in Repository:</strong> <a data-start="1733" data-end="1853" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Sidduri2025/RehabEdge/blob/main/database/seed_data_RehabEdge.sql">seed_data_RehabEdge.sql on GitHub<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<p data-start="1857" data-end="2006">The SQL file creates all tables and inserts dummy data for testing.<br data-start="1924" data-end="1927">
It is committed in the main GitHub repository and verified locally using MySQL.</p>
<hr data-start="2008" data-end="2011">
<h2 data-start="2013" data-end="2049">Loading Instructions (MySQL Only)</h2>
<blockquote data-start="2051" data-end="2124">
<p data-start="2053" data-end="2124"><strong data-start="2053" data-end="2062">Note:</strong> Ensure MySQL is installed on your computer before proceeding.</p>
</blockquote>
<h3 data-start="2126" data-end="2174">Step 1: Open Command Prompt as Administrator</h3>
<h3 data-start="2176" data-end="2203">Step 2: Log in to MySQL</h3>
<pre class="overflow-visible!" data-start="2204" data-end="2232"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mysql -u root -p
</span></span></code></div></div></pre>
<ul data-start="2234" data-end="2396">
<li data-start="2234" data-end="2294">
<p data-start="2236" data-end="2294"><code data-start="2236" data-end="2245">-u root</code> specifies you are logging in as the root user.</p>
</li>
<li data-start="2295" data-end="2396">
<p data-start="2297" data-end="2396"><code data-start="2297" data-end="2301">-p</code> tells MySQL to prompt for your password.<br data-start="2342" data-end="2345">
Enter your MySQL root password and press <strong data-start="2386" data-end="2395">Enter</strong>.</p>
</li>
</ul>
<hr data-start="2398" data-end="2401">
<h3 data-start="2403" data-end="2434">Step 3: Create the Database</h3>
<pre class="overflow-visible!" data-start="2435" data-end="2487"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">CREATE</span></span><span> DATABASE rehabedge;
USE rehabedge;
</span></span></code></div></div></pre>
<p data-start="2489" data-end="2558">This creates a new database named <strong data-start="2523" data-end="2536">rehabedge</strong> and switches into it.</p>
<hr data-start="2560" data-end="2563">
<h3 data-start="2565" data-end="2595">Step 4: Load the Seed Data</h3>
<ol data-start="2597" data-end="2724">
<li data-start="2597" data-end="2673">
<p data-start="2600" data-end="2673">Download the file <code data-start="2618" data-end="2643">seed_data_RehabEdge.sql</code> from the GitHub repository.</p>
</li>
<li data-start="2674" data-end="2724">
<p data-start="2677" data-end="2724">Load it into MySQL using the following command:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="2726" data-end="2819"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mysql -u root -p rehabedge &lt; </span><span><span class="hljs-string">"C:\Users\S578137\Downloads\seed_data_RehabEdge.sql"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2821" data-end="2964">Enter your root password again when prompted.<br data-start="2866" data-end="2869">
This command will execute all table creation and insert statements from the file automatically.</p>
<hr data-start="2966" data-end="2969">
<h3 data-start="2971" data-end="2989">Step 5: Verify</h3>
<p data-start="2990" data-end="3061">Run the following commands to confirm the data was loaded successfully:</p>
<pre class="overflow-visible!" data-start="3063" data-end="3145"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span><span class="hljs-keyword">SHOW</span></span><span> TABLES;
</span><span><span class="hljs-keyword">SELECT</span></span><span> </span><span><span class="hljs-built_in">COUNT</span></span><span>(</span><span><span class="hljs-operator">*</span></span><span>) </span><span><span class="hljs-keyword">FROM</span></span><span> Doctor;
</span><span><span class="hljs-keyword">SELECT</span></span><span> </span><span><span class="hljs-built_in">COUNT</span></span><span>(</span><span><span class="hljs-operator">*</span></span><span>) </span><span><span class="hljs-keyword">FROM</span></span><span> Patient;
</span></span></code></div></div></pre>
<hr data-start="3147" data-end="3150">
<h3 data-start="3152" data-end="3174">Step 6: Exit MySQL</h3>
<pre class="overflow-visible!" data-start="3175" data-end="3191"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-sql"><span><span>EXIT;
</span></span></code></div></div></pre>
<hr data-start="3193" data-end="3196">
<h2 data-start="3198" data-end="3209">✅ Result</h2>
<p data-start="3210" data-end="3301">The <strong data-start="3214" data-end="3227">rehabedge</strong> database is now created and successfully loaded with all the seed data.</p>
<!--EndFragment-->
</body>
</html>Seed Data
Wiki Integration: Functional Requirements List

[Functional Requirements List (Iteration 2)](https://github.com/Sidduri2025/RehabEdge/wiki/Functional-Requirements-List(Iteration2))

Project Title: RehabEdge – Remote Physical Therapy with Edge AI (Group – 04)

Overview

The RehabEdge system supports doctors and patients through remote therapy, exercise monitoring, and AI-based posture analysis.
To safely test these features, a complete set of seed data has been created.
This data simulates real-world scenarios such as user accounts, exercise plans, session logs, and AI reports — without using any production information.

Database Schema

From the Functional Requirements List, the key entities identified are:

Entity	Purpose
UserCredentials	Stores encrypted login credentials for all users
Doctor	Stores doctor profiles, specialization, and availability
Patient	Stores patient profiles, contact details, and assigned doctor
Exercise	Stores exercise catalog and AI model references
PatientExercisePlan	Defines personalized plans (Doctor–Patient–Exercise link)
Session	Records session details and metadata
Notification	Stores reminders and alerts for patients
Report	Stores generated progress reports
DataStorage	Stores system backup metadata
Seed Data File

File name: seed_data_RehabEdge.sql

Location in Repository: [seed_data_RehabEdge.sql on GitHub](https://github.com/Sidduri2025/RehabEdge/blob/main/database/seed_data_RehabEdge.sql)

The SQL file creates all tables and inserts dummy data for testing.
It is committed in the main GitHub repository and verified locally using MySQL.

Loading Instructions (MySQL Only)

Note: Ensure MySQL is installed on your computer before proceeding.

Step 1: Open Command Prompt as Administrator
Step 2: Log in to MySQL
mysql -u root -p


-u root specifies you are logging in as the root user.

-p tells MySQL to prompt for your password.
Enter your MySQL root password and press Enter.

Step 3: Create the Database
CREATE DATABASE rehabedge;
USE rehabedge;


This creates a new database named rehabedge and switches into it.

Step 4: Load the Seed Data

Download the file seed_data_RehabEdge.sql from the GitHub repository.

Load it into MySQL using the following command:

mysql -u root -p rehabedge < "C:\Users\S578137\Downloads\seed_data_RehabEdge.sql"


Enter your root password again when prompted.
This command will execute all table creation and insert statements from the file automatically.

Step 5: Verify

Run the following commands to confirm the data was loaded successfully:

SHOW TABLES;
SELECT COUNT(*) FROM Doctor;
SELECT COUNT(*) FROM Patient;

Step 6: Exit MySQL
EXIT;

✅ Result

The rehabedge database is now created and successfully loaded with all the seed data.