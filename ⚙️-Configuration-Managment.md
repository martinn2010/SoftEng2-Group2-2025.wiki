<html>
<body>
<!--StartFragment--><h1 data-start="180" data-end="214">📘 Configuration Management Plan</h1>
<h2 data-start="216" data-end="235"><strong data-start="219" data-end="235">Introduction</strong></h2>
<p data-start="236" data-end="599">The purpose of this configuration plan is to track the expected versioning with successive software development, as well as to define the plan's limitations and the responsibilities, authorities, policies, resources, and schedule we will have, ensuring product integrity, facilitating change control, and optimizing system control throughout its entire lifecycle.</p>
<p data-start="601" data-end="795">The scope of the configuration plan encompasses all software components, client requirements documents, the development phase, source code, and system manuals for both the client and the server.</p>
<p data-start="797" data-end="1187">The configuration elements will consist of the system components developed in each iteration. Each component will correspond to an implemented module or functionality and will be managed through specific branches in the Git repository, following the GitFlow model. This ensures that each iteration produces controlled and traceable versions of the components that make up the final product.</p>
<h2 data-start="1189" data-end="1243"><strong data-start="1192" data-end="1243">Criteria for Identifying Configuration Elements</strong></h2>
<p data-start="1244" data-end="1543">Configuration management will be applied to all project artifacts, such as requirements documents, source code, metadata databases, scripts, and user manuals.<br data-start="1402" data-end="1405">
Each configuration item will have a unique identifier and will be controlled through the Git repository, applying <strong data-start="1519" data-end="1542">semantic versioning</strong>.</p>
<hr data-start="1545" data-end="1548">
<h2 data-start="1550" data-end="1584"><strong data-start="1553" data-end="1584">Limitations and Assumptions</strong></h2>
<ul data-start="1585" data-end="2467">
<li data-start="1585" data-end="1681">
<p data-start="1587" data-end="1681">The project is constrained by the client’s financial resources and a fixed development budget.</p>
</li>
<li data-start="1682" data-end="1776">
<p data-start="1684" data-end="1776">The work schedule is based on <strong data-start="1714" data-end="1733">8-hour workdays</strong>, <strong data-start="1735" data-end="1756">40 hours per week</strong>, with weekends off.</p>
</li>
<li data-start="1777" data-end="1882">
<p data-start="1779" data-end="1834">To meet deadlines, work will include <strong data-start="1816" data-end="1833">two Saturdays</strong>:</p>
<ul data-start="1837" data-end="1882">
<li data-start="1837" data-end="1858">
<p data-start="1839" data-end="1858">November 15, 2025</p>
</li>
<li data-start="1861" data-end="1882">
<p data-start="1863" data-end="1882">November 29, 2025</p>
</li>
</ul>
</li>
<li data-start="1883" data-end="2012">
<p data-start="1885" data-end="2012">Three components will be completed per week, except during weeks 3 and 4, when two components will be worked on simultaneously.</p>
</li>
<li data-start="2013" data-end="2144">
<p data-start="2015" data-end="2144">Although one iteration doesn't necessarily mean one component, project organization has assigned <strong data-start="2112" data-end="2143">one component per iteration</strong>.</p>
</li>
<li data-start="2145" data-end="2267">
<p data-start="2147" data-end="2168">The team consists of:</p>
<ul data-start="2171" data-end="2267">
<li data-start="2171" data-end="2214">
<p data-start="2173" data-end="2214"><strong data-start="2173" data-end="2214">2 requirements specialists &amp; analysts</strong></p>
</li>
<li data-start="2217" data-end="2249">
<p data-start="2219" data-end="2249"><strong data-start="2219" data-end="2249">3 designers &amp; implementers</strong></p>
</li>
<li data-start="2252" data-end="2267">
<p data-start="2254" data-end="2267"><strong data-start="2254" data-end="2267">2 testers</strong></p>
</li>
</ul>
</li>
<li data-start="2268" data-end="2467">
<p data-start="2270" data-end="2351">The system will be completed on <strong data-start="2302" data-end="2318">December 5th</strong>, followed by a transition phase:</p>
<ul data-start="2354" data-end="2467">
<li data-start="2354" data-end="2390">
<p data-start="2356" data-end="2390"><strong data-start="2356" data-end="2374">Alpha testing:</strong> December 8–11</p>
</li>
<li data-start="2393" data-end="2429">
<p data-start="2395" data-end="2429"><strong data-start="2395" data-end="2412">Beta testing:</strong> December 12–17</p>
</li>
<li data-start="2432" data-end="2467">
<p data-start="2434" data-end="2467"><strong data-start="2434" data-end="2453">Final delivery:</strong> December 19</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2469" data-end="2472">
<h2 data-start="2474" data-end="2518"><strong data-start="2477" data-end="2518">Plan Responsibilities and Authorities</strong></h2>
<ul data-start="2519" data-end="2820">
<li data-start="2519" data-end="2591">
<p data-start="2521" data-end="2591">The <strong data-start="2525" data-end="2563">Configuration Management Authority</strong> is the project coordinator.</p>
</li>
<li data-start="2592" data-end="2746">
<p data-start="2594" data-end="2619">Responsibilities include:</p>
<ul data-start="2622" data-end="2746">
<li data-start="2622" data-end="2694">
<p data-start="2624" data-end="2694">Ensuring configuration management activities are planned and executed.</p>
</li>
<li data-start="2697" data-end="2746">
<p data-start="2699" data-end="2746">Approving and evaluating configuration changes.</p>
</li>
</ul>
</li>
<li data-start="2747" data-end="2820">
<p data-start="2749" data-end="2820">All team members are responsible for ensuring compliance with the plan.</p>
</li>
</ul>
<hr data-start="2822" data-end="2825">
<h2 data-start="2827" data-end="2842"><strong data-start="2830" data-end="2842">Schedule</strong></h2>
<p data-start="2843" data-end="2930">The project timeline follows the same schedule defined in the project’s Excel planning.</p>
<p data-start="2932" data-end="3013">Each use case begins with <strong data-start="2958" data-end="2968">v1.0.0</strong>, representing the first full implementation.</p>
<p data-start="3015" data-end="3080">Semantic Versioning will ensure consistent and traceable updates.</p>
<hr data-start="3082" data-end="3085">
<h2 data-start="3087" data-end="3120"><strong data-start="3090" data-end="3120">Component Versioning Table</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Version | Completion Date
-- | -- | --
Component 1 | v1.0.0 | 15/11/2025
Component 2 | v1.0.0 | 15/11/2025
Component 3 | v1.0.0 | 15/11/2025
Component 4 | v1.0.0 | 21/11/2025
Component 5 | v1.0.0 | 21/11/2025
Component 6 | v1.0.0 | 21/11/2025
Component 7 | v1.0.0 | 28/11/2025
Component 8 | v1.0.0 | 28/11/2025
Component 9 | v1.0.0 | 28/11/2025
Component 10 | v1.0.0 | 2/12/2025
Component 11 | v1.0.0 | 2/12/2025
Component 12 | v1.0.0 | 2/12/2025
Component 13 | v1.0.0 | 5/12/2025
Component 14 | v1.0.0 | 5/12/2025
Component 15 | Not implemented | —
Component 16 | Not implemented | —
Component 17 | Not implemented | —
Component 18 | Not implemented | —
Component 19 | Not implemented | —
Component 20 | Not implemented | —
Component 21 | Not implemented | —
Component 22 | Not implemented | —
Component 23 | Not implemented | —
Component 24 | Not implemented | —
Component 25 | Not implemented | —
Component 26 | Not implemented | —
Component 27 | Not implemented | —

</div></div>
<hr data-start="4246" data-end="4249">
<h2 data-start="4251" data-end="4277"><strong data-start="4254" data-end="4277">CM Responsibilities</strong></h2>
<ul data-start="4278" data-end="4624">
<li data-start="4278" data-end="4473">
<p data-start="4280" data-end="4329">The project uses the <strong data-start="4301" data-end="4318">GitFlow model</strong>, ensuring:</p>
<ul data-start="4332" data-end="4473">
<li data-start="4332" data-end="4377">
<p data-start="4334" data-end="4377">separation of development and stable code</p>
</li>
<li data-start="4380" data-end="4402">
<p data-start="4382" data-end="4402">collaborative work</p>
</li>
<li data-start="4405" data-end="4473">
<p data-start="4407" data-end="4473">dedicated branches for features, testing, releases, and hotfixes</p>
</li>
</ul>
</li>
<li data-start="4474" data-end="4624">
<p data-start="4476" data-end="4535">Before each release, a <strong data-start="4499" data-end="4522">configuration audit</strong> will verify:</p>
<ul data-start="4538" data-end="4624">
<li data-start="4538" data-end="4564">
<p data-start="4540" data-end="4564">requirement compliance</p>
</li>
<li data-start="4567" data-end="4595">
<p data-start="4569" data-end="4595">correct version labeling</p>
</li>
<li data-start="4598" data-end="4624">
<p data-start="4600" data-end="4624">repository consistency</p>
</li>
</ul>
</li>
</ul>
<hr data-start="4626" data-end="4629">
<h2 data-start="4631" data-end="4678"><strong data-start="4634" data-end="4678">Planned Activities, Agenda and Resources</strong></h2>
<ul data-start="4679" data-end="4928">
<li data-start="4679" data-end="4717">
<p data-start="4681" data-end="4717">Follows the global project schedule.</p>
</li>
<li data-start="4718" data-end="4763">
<p data-start="4720" data-end="4763"><strong data-start="4720" data-end="4736">Iteration 0:</strong> Requirements and planning.</p>
</li>
<li data-start="4764" data-end="4845">
<p data-start="4766" data-end="4845">Later iterations: Incremental development and pre-release configuration audits.</p>
</li>
<li data-start="4846" data-end="4928">
<p data-start="4848" data-end="4928"><strong data-start="4848" data-end="4855">Git</strong> is the primary tool for version control, traceability, and organization.</p>
</li>
</ul>
<hr data-start="4930" data-end="4933">
<h2 data-start="4935" data-end="4961"><strong data-start="4938" data-end="4961">CM Plan Maintenance</strong></h2>
<p data-start="4962" data-end="5106">This plan is a <em data-start="4977" data-end="4994">living document</em> and will be updated as requirements or project structure change.<br data-start="5059" data-end="5062">
Periodic reviews occur after each iteration.</p>
<p data-start="5108" data-end="5153">The plan will guide each new phase to ensure:</p>
<ul data-start="5154" data-end="5232">
<li data-start="5154" data-end="5178">
<p data-start="5156" data-end="5178">changes are feasible</p>
</li>
<li data-start="5179" data-end="5202">
<p data-start="5181" data-end="5202">properly documented</p>
</li>
<li data-start="5203" data-end="5232">
<p data-start="5205" data-end="5232">maintain system integrity</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>