<html>
<body>
<!--StartFragment--><h1 data-start="4458" data-end="4495">📘 <strong data-start="4463" data-end="4495">PAGE 5 — Running Predictions</strong></h1>
<h2 data-start="4497" data-end="4523"><strong data-start="4500" data-end="4523">Running Predictions</strong></h2>
<p data-start="4525" data-end="4588">Use <code data-start="4529" data-end="4541">predict.py</code> to generate predictions using any saved model.</p>
<hr data-start="4590" data-end="4593">
<h3 data-start="4595" data-end="4617"><strong data-start="4599" data-end="4617">1. Basic Usage</strong></h3>
<pre class="overflow-visible!" data-start="4619" data-end="4746"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python predict.py --model_path models/churn_model_random_forest.pkl --input data/new_customers.csv --out_dir output
</span></span></code></div></div></pre>
<hr data-start="4748" data-end="4751">
<h3 data-start="4753" data-end="4776"><strong data-start="4757" data-end="4776">2. Input Format</strong></h3>
<p data-start="4778" data-end="4843">The input file should contain all feature columns except <code data-start="4835" data-end="4842">churn</code>.</p>
<p data-start="4845" data-end="4853">Example:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
customer_id | tenure_months | monthly_charges | contract_type
-- | -- | -- | --
101 | 12 | 80 | month-to-month
102 | 5 | 60 | one-year

</div></div>
<ul data-start="5183" data-end="5241">
<li data-start="5183" data-end="5204">
<p data-start="5185" data-end="5204"><code data-start="5185" data-end="5193">y_pred</code> → 1 or 0</p>
</li>
<li data-start="5205" data-end="5241">
<p data-start="5207" data-end="5241"><code data-start="5207" data-end="5216">y_proba</code> → probability of churn</p></li></ul><!--EndFragment-->
</body>
</html>