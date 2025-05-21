Welcome to the Evolving-Scheme-in-Billing- wiki!

<html>
<body>
<!--StartFragment--><h3 data-start="373" data-end="414" class="">📈 Evolving Schema in Telecom Billing</h3>
<p data-start="416" data-end="441" class="">Telecom billing involves:</p>
<ul data-start="442" data-end="797">
<li data-start="442" data-end="587" class="">
<p data-start="444" data-end="587" class=""><strong data-start="444" data-end="474">Call Detail Records (CDRs)</strong>: Dynamic schemas due to changing service plans, regulatory compliance, and technology evolution (e.g., 2G → 5G).</p>
</li>
<li data-start="588" data-end="705" class="">
<p data-start="590" data-end="705" class=""><strong data-start="590" data-end="606">Usage Events</strong>: Internet, SMS, roaming, OTT (over-the-top) services, with schema changes to support new metadata.</p>
</li>
<li data-start="706" data-end="797" class="">
<p data-start="708" data-end="797" class=""><strong data-start="708" data-end="737">Customer and Account Data</strong>: Adding new fields (e.g., promotional flags, segment tags).</p>
</li>
</ul>
<p data-start="799" data-end="839" class="">Key characteristics of evolving schemas:</p>
<ul data-start="840" data-end="989">
<li data-start="840" data-end="875" class="">
<p data-start="842" data-end="875" class="">Addition of fields (non-breaking)</p>
</li>
<li data-start="876" data-end="911" class="">
<p data-start="878" data-end="911" class="">Type changes (e.g., int to float)</p>
</li>
<li data-start="912" data-end="947" class="">
<p data-start="914" data-end="947" class="">Removal or deprecation of columns</p>
</li>
<li data-start="948" data-end="989" class="">
<p data-start="950" data-end="989" class="">Need for backward/forward compatibility</p>
</li>
</ul>
<hr data-start="991" data-end="994" class="">
<h2 data-start="996" data-end="1034" class="">📘 Apache Parquet vs Apache Iceberg</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Feature | Parquet | Iceberg
-- | -- | --
Format Type | Columnar storage format | Table format (built on Parquet, ORC, Avro)
Schema Evolution | Limited (supports adding fields) | Full support (add/remove/change type with versioning)
ACID Transactions | ❌ | ✅
Partition Evolution | ❌ | ✅
Metadata Management | Basic | Rich metadata with snapshot/version tracking
Time Travel & Rollback | ❌ | ✅
Merge/Delete/Update | ❌ | ✅
File Format Support | Parquet, Avro, ORC | Parquet, Avro, ORC

</div></div><!--EndFragment-->
</body>
</html>
