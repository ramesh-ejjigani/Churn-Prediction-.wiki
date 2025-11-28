<html>
<body>
<!--StartFragment--><h1 data-start="3373" data-end="3409">📘 <strong data-start="3378" data-end="3409">PAGE 4 — Training the Model</strong></h1>
<h2 data-start="3411" data-end="3436"><strong data-start="3414" data-end="3436">Training the Model</strong></h2>
<p data-start="3438" data-end="3505">Training is handled by <code data-start="3461" data-end="3471">train.py</code>, which runs the full ML pipeline:</p>
<ul data-start="3507" data-end="3669">
<li data-start="3507" data-end="3524">
<p data-start="3509" data-end="3524">Preprocessing</p>
</li>
<li data-start="3525" data-end="3547">
<p data-start="3527" data-end="3547">Encoding + scaling</p>
</li>
<li data-start="3548" data-end="3568">
<p data-start="3550" data-end="3568">Train/test split</p>
</li>
<li data-start="3569" data-end="3594">
<p data-start="3571" data-end="3594">Hyperparameter tuning</p>
</li>
<li data-start="3595" data-end="3611">
<p data-start="3597" data-end="3611">Model saving</p>
</li>
<li data-start="3612" data-end="3630">
<p data-start="3614" data-end="3630">Metrics report</p>
</li>
<li data-start="3631" data-end="3650">
<p data-start="3633" data-end="3650">Predictions CSV</p>
</li>
<li data-start="3651" data-end="3669">
<p data-start="3653" data-end="3669">Optional SMOTE</p>
</li>
</ul>
<hr data-start="3671" data-end="3674">
<h2 data-start="3676" data-end="3708"><strong data-start="3679" data-end="3708">1. Basic Training Command</strong></h2>
<pre class="overflow-visible!" data-start="3710" data-end="3754"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train.py --out_dir output
</span></span></code></div></div></pre>
<p data-start="3756" data-end="3813">This generates synthetic data and trains a Random Forest.</p>
<hr data-start="3815" data-end="3818">
<h2 data-start="3820" data-end="3857"><strong data-start="3823" data-end="3857">2. Train with Your Own Dataset</strong></h2>
<pre class="overflow-visible!" data-start="3859" data-end="3930"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train.py --data data/churn_data.csv --out_dir output
</span></span></code></div></div></pre>
<hr data-start="3932" data-end="3935">
<h2 data-start="3937" data-end="3962"><strong data-start="3940" data-end="3962">3. Choose ML Model</strong></h2>
<pre class="overflow-visible!" data-start="3964" data-end="4078"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train.py --model lightgbm
python train.py --model xgboost
python train.py --model random_forest
</span></span></code></div></div></pre>
<hr data-start="4080" data-end="4083">
<h2 data-start="4085" data-end="4129"><strong data-start="4088" data-end="4129">4. Enable SMOTE (for imbalanced data)</strong></h2>
<pre class="overflow-visible!" data-start="4131" data-end="4172"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train.py --apply_smote
</span></span></code></div></div></pre>
<hr data-start="4174" data-end="4177">
<h2 data-start="4179" data-end="4201"><strong data-start="4182" data-end="4201">5. Output Files</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
File | Description
-- | --
output/metrics.json | Performance metrics
output/predictions.csv | Predictions on test set
models/churn_model_xxx.pkl | Saved model
output/run.log | Logs
output/report.html | Summary

</div></div><!--EndFragment-->
</body>
</html>