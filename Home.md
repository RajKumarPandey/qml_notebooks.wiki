<html>
<body>
<!--StartFragment--><h2 data-start="166" data-end="226">🧠 Quantum Machine Learning (QML) for Cybersecurity &amp; PKI</h2>
<p data-start="228" data-end="465">Welcome to the <strong data-start="243" data-end="265">QML Notebooks Wiki</strong>! This project explores how <strong data-start="293" data-end="321">Quantum Machine Learning</strong> can be applied to real-world security problems like <strong data-start="374" data-end="395">PKI trust scoring</strong>, <strong data-start="397" data-end="418">anomaly detection</strong>, and <strong data-start="424" data-end="464">cryptographic pattern classification</strong>.</p>
<p data-start="467" data-end="500">This wiki will guide you through:</p>
<ul data-start="501" data-end="632">
<li data-start="501" data-end="528">
<p data-start="503" data-end="528">✅ Setup &amp; prerequisites</p>
</li>
<li data-start="529" data-end="553">
<p data-start="531" data-end="553">📊 Dataset structure</p>
</li>
<li data-start="554" data-end="607">
<p data-start="556" data-end="607">🧪 Notebook walkthroughs (Qiskit, TFQ, PennyLane)</p>
</li>
<li data-start="608" data-end="632">
<p data-start="610" data-end="632">🚀 Future extensions</p>
</li>
</ul>
<hr data-start="634" data-end="637">
<h3 data-start="639" data-end="667">🔧 Setup &amp; Prerequisites</h3>
<p data-start="669" data-end="817">Each notebook runs on <strong data-start="691" data-end="707">Google Colab</strong> and installs its own dependencies. No local quantum hardware is needed — all execution happens on simulators.</p>
<p data-start="819" data-end="924">Just click “Open in Colab” or upload the <code data-start="860" data-end="868">.ipynb</code> files into <a data-start="880" data-end="923" rel="noopener" target="_new" class="cursor-pointer">Colab</a>.</p>
<blockquote data-start="926" data-end="996">
<p data-start="928" data-end="996">🗂️ Dataset used: <code data-start="946" data-end="973">synthetic_pki_dataset.csv</code> (included in the repo)</p>
</blockquote>
<hr data-start="998" data-end="1001">
<h3 data-start="1003" data-end="1026">📁 Dataset Overview</h3>
<p data-start="1028" data-end="1094">This synthetic dataset simulates certificate metadata used in PKI:</p>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Column | Description
-- | --
cert_expiry_days | Days until certificate expires
signature_algorithm | Encoded as SHA256=2, SHA1=1, MD5=0
key_length | 1024, 2048, or 4096
revocation_status | 1 = Revoked, 0 = Valid
trusted_CA | 1 = Trusted CA, 0 = Untrusted
label | 1 = Trusted certificate, 0 = Untrusted

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="1641" data-end="1644">
<h3 data-start="1646" data-end="1662">🧪 Notebooks</h3>
<h4 data-start="1664" data-end="1733">📘 <a data-start="1672" data-end="1733" class="cursor-pointer" rel="noopener">Qiskit Notebook</a></h4>
<ul data-start="1734" data-end="1830">
<li data-start="1734" data-end="1783">
<p data-start="1736" data-end="1783">Uses <strong data-start="1741" data-end="1763">Quantum SVM (QSVC)</strong> with <code data-start="1769" data-end="1783">ZZFeatureMap</code></p>
</li>
<li data-start="1784" data-end="1830">
<p data-start="1786" data-end="1830">Classifies certificates as trusted/untrusted</p>
</li>
</ul>
<h4 data-start="1832" data-end="1910">📘 <a data-start="1840" data-end="1910" class="cursor-pointer" rel="noopener">TensorFlow Quantum Notebook</a></h4>
<ul data-start="1911" data-end="2005">
<li data-start="1911" data-end="1954">
<p data-start="1913" data-end="1954">Builds a <strong data-start="1922" data-end="1954">Quantum Neural Network (QNN)</strong></p>
</li>
<li data-start="1955" data-end="2005">
<p data-start="1957" data-end="2005">Models trust behavior with single-qubit encoding</p>
</li>
</ul>
<h4 data-start="2007" data-end="2082">📘 <a data-start="2015" data-end="2082" class="cursor-pointer" rel="noopener">PennyLane Notebook</a></h4>
<ul data-start="2083" data-end="2179">
<li data-start="2083" data-end="2132">
<p data-start="2085" data-end="2132">Implements a <strong data-start="2098" data-end="2132">Variational Quantum Classifier</strong></p>
</li>
<li data-start="2133" data-end="2179">
<p data-start="2135" data-end="2179">Trains hybrid circuit on scaled PKI metadata</p>
</li>
</ul>
<hr data-start="2181" data-end="2184">
<h3 data-start="2186" data-end="2204">🚀 Future Work</h3>
<ul data-start="2206" data-end="2389">
<li data-start="2206" data-end="2273">
<p data-start="2208" data-end="2273">Expand dataset using real-world PKI sources like crt.sh or Censys</p>
</li>
<li data-start="2274" data-end="2327">
<p data-start="2276" data-end="2327">Implement QML models on real hardware (IBM Q, IonQ)</p>
</li>
<li data-start="2328" data-end="2389">
<p data-start="2330" data-end="2389">Integrate with SOC tools for live quantum inference testing</p>
</li>
</ul>
<hr data-start="2391" data-end="2394">
<h3 data-start="2396" data-end="2427">👨‍💻 Contributions Welcome</h3>
<p data-start="2428" data-end="2553">Fork the repo, try the notebooks, suggest enhancements, or raise issues!<br data-start="2500" data-end="2503">
Let's make cybersecurity quantum-ready — together.</p><!--EndFragment-->
</body>
</html>