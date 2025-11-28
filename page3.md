<html>
<body>
<!--StartFragment--><h1 data-start="2307" data-end="2346">📘 <strong data-start="2312" data-end="2346">PAGE 3 — Dataset Documentation</strong></h1>
<h2 data-start="2348" data-end="2376"><strong data-start="2351" data-end="2376">Dataset Documentation</strong></h2>
<p data-start="2378" data-end="2527">This project works with any dataset structured for churn prediction.<br data-start="2446" data-end="2449">
If no dataset is provided, a <strong data-start="2478" data-end="2499">synthetic dataset</strong> is automatically generated.</p>
<hr data-start="2529" data-end="2532">
<h2 data-start="2534" data-end="2560"><strong data-start="2537" data-end="2560">1. Expected Columns</strong></h2>
<p data-start="2561" data-end="2588">The dataset should include:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Column Name | Type | Description
-- | -- | --
customer_id | int | Unique ID
tenure_months | int | How long customer has been active
monthly_charges | float | Current billing amount
total_charges | float | Lifetime billing
num_support_tickets | int | Support interactions
contract_type | category | month-to-month / one-year / two-year
payment_method | category | eft / credit card / mailed check
is_senior | 0/1 | Senior citizen
churn | 0/1 | Target label

</div></div>
<hr data-start="3114" data-end="3117">
<h2 data-start="3119" data-end="3142"><strong data-start="3122" data-end="3142">2. Target Column</strong></h2>
<p data-start="3143" data-end="3152"><code data-start="3143" data-end="3150">churn</code></p>
<ul data-start="3153" data-end="3202">
<li data-start="3153" data-end="3176">
<p data-start="3155" data-end="3176"><code data-start="3155" data-end="3158">1</code> → customer left</p>
</li>
<li data-start="3177" data-end="3202">
<p data-start="3179" data-end="3202"><code data-start="3179" data-end="3182">0</code> → customer stayed</p>
</li>
</ul>
<hr data-start="3204" data-end="3207">
<h2 data-start="3209" data-end="3233"><strong data-start="3212" data-end="3233">3. Synthetic Data</strong></h2>
<p data-start="3234" data-end="3280">If no dataset is passed, the system generates:</p>
<ul data-start="3282" data-end="3366">
<li data-start="3282" data-end="3297">
<p data-start="3284" data-end="3297">1,000+ rows</p>
</li>
<li data-start="3298" data-end="3326">
<p data-start="3300" data-end="3326">Realistic churn patterns</p>
</li>
<li data-start="3327" data-end="3366">
<p data-start="3329" data-end="3366">Useful for demos or experimentation</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>