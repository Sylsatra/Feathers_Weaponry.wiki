<hr>
<h1><strong>🏹 Feathers Weaponry – Build &amp; Run Guide</strong></h1>
<h2><strong>📜 Table of Contents</strong></h2>
<ul>
<li><strong>Cloning the Mod</strong></li>
<li><strong>Setting Up the Development Environment</strong></li>
<li><strong>Running the Mod in Development</strong></li>
<li><strong>Building the Mod</strong></li>
<li><strong>Modifying the Code &amp; Configuration</strong></li>
<li><strong>Troubleshooting</strong></li>
</ul>
<hr>
<h2><strong>📥 Cloning the Mod</strong></h2>
<p>First, clone the <strong>Feathers Weaponry</strong> mod from GitHub.</p>
<h3><strong>Mac &amp; Linux:</strong></h3>
<pre><code class="language-sh">git clone https://github.com/Sylsatra/FeathersWeaponry.git
cd FeathersWeaponry
</code></pre>
<h3><strong>Windows (CMD or PowerShell):</strong></h3>
<pre><code class="language-powershell">git clone https://github.com/Sylsatra/FeathersWeaponry.git
cd FeathersWeaponry
</code></pre>
<hr>
<h2><strong>⚙️ Setting Up the Development Environment</strong></h2>
<p>Before building the mod, you need to set up your development environment.</p>
<h3><strong>1️⃣ Install Java 17</strong></h3>
<p>Ensure you have <strong>Java 17</strong> installed, as Forge 1.18.2 requires it.</p>
<h3><strong>2️⃣ Generate Minecraft Forge Workspace</strong></h3>
<p>Once Java 17 is installed, navigate to your mod folder and run:</p>
<h4><strong>Mac &amp; Linux:</strong></h4>
<pre><code class="language-sh">./gradlew genEclipseRuns
</code></pre>
<h4><strong>Windows (CMD or PowerShell):</strong></h4>
<pre><code class="language-powershell">gradlew genEclipseRuns
</code></pre>
<p>This sets up <strong>Forge and dependencies</strong> for development.</p>
<hr>
<h2><strong>🚀 Running the Mod in Development</strong></h2>
<p>To test the mod in Minecraft without building a <code inline="">.jar</code> file:</p>
<h3><strong>Run the Mod in a Dev Environment</strong></h3>
<h4><strong>Mac &amp; Linux:</strong></h4>
<pre><code class="language-sh">./gradlew runClient
</code></pre>
<h4><strong>Windows (CMD or PowerShell):</strong></h4>
<pre><code class="language-powershell">gradlew runClient
</code></pre>
<ul>
<li>This launches <strong>Minecraft Forge with your mod installed</strong>.</li>
<li>Any code changes will <strong>take effect immediately</strong> after restarting the client.</li>
</ul>
<hr>
<h2><strong>📦 Building the Mod</strong></h2>
<p>When you’re ready to package your mod into a <code inline="">.jar</code> file:</p>
<h3><strong>Mac &amp; Linux:</strong></h3>
<pre><code class="language-sh">./gradlew build
</code></pre>
<h3><strong>Windows (CMD or PowerShell):</strong></h3>
<pre><code class="language-powershell">gradlew build
</code></pre>
<p>Once finished, the <code inline="">.jar</code> file will be located in:<br>
📂 <code inline="">build/libs/FeathersWeaponry-1.18.2.jar</code></p>
<hr>
<h2><strong>🛠️ Modifying the Code &amp; Configuration</strong></h2>

File | What It Does | Location
-- | -- | --
FeathersWeaponry.java | Main mod class | src/main/java/com/example/feathers_weaponry/
FeathersWeaponryConfig.java | Config file settings | src/main/java/com/example/feathers_weaponry/
mods.toml | Mod metadata & dependencies | src/main/resources/META-INF/mods.toml
build.gradle | Gradle build script | Root folder (FeathersWeaponry/)
validBowItems & validWeaponItems | Configurable item lists | src/main/resources


<h3><strong>Editing Configuration</strong></h3>
<p>Modify <code inline="">FeathersWeaponryConfig.java</code> to:</p>
<ul>
<li>Change <strong>draw time before feather deduction</strong> (<code inline="">drawTimeThreshold</code>).</li>
<li>Adjust <strong>bubble threshold</strong> (<code inline="">bubbleThreshold</code>).</li>
<li>Add <strong>new weapons &amp; bows</strong> to feather consumption.</li>
</ul>
<hr>
<h2><strong>❓ Troubleshooting</strong></h2>
<h3><strong>1️⃣ Gradle Fails to Build</strong></h3>
<h4><strong>Error: Java Version Issue</strong></h4>
<p>If Gradle fails with a <strong>Java version error</strong>, check your Java version:</p>
<pre><code class="language-sh">java -version
</code></pre>
<p>Make sure it's <strong>Java 17</strong>. If not, install it as shown earlier.</p>
<h3><strong>2️⃣ Game Crashes on Launch</strong></h3>
<p>Check your logs in:
📂 <code inline="">run/logs/latest.log</code></p>
<p>Common issues:</p>
<ul>
<li><strong>Incorrect dependency in <code inline="">mods.toml</code></strong> → Check <code inline="">versionRange</code>.</li>
<li><strong>Modded weapons not working?</strong> → Add them to <code inline="">validWeaponItems</code> in <code inline="">FeathersWeaponryConfig.java</code>.</li>
</ul>
<hr>
<h2><strong>🎯 Conclusion</strong></h2>
<p>Now you can <strong>build, test, and modify</strong> the <strong>Feathers Weaponry</strong> mod with ease!<br>
If you have any issues, open an <strong>issue on GitHub</strong>. 🚀🔥</p>
<hr>