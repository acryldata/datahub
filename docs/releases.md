
# DataHub Releases

## Summary

| Version | Release Date | Links |
| ------- | ------------ | ----- |
| **v1.10.0** | 2026-12-10 |[Release Notes](#v1-10-0), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.10.0) |
| **v1.9.1** | 2026-11-19 |[Release Notes](#v1-9-1), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.9.1) |
| **v1.9.0** | 2026-11-16 |[Release Notes](#v1-9-0), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.9.0) |
| **v1.6.0.5** | 2026-11-12 |[Release Notes](#v1-6-0-5), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.5) |
| **v1.6.0.4** | 2026-10-29 |[Release Notes](#v1-6-0-4), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.4) |
| **v1.8.0** | 2026-10-12 |[Release Notes](#v1-8-0), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.8.0) |
| **v1.6.0.3** | 2026-09-25 |[Release Notes](#v1-6-0-3), [View on GitHub](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.3) |


## [v1.10.0](https://github.com/datahub-project/datahub/releases/tag/v1.10.0) {#v1-10-0}

Released on 2026-12-10 by [@datahub-release-bot[bot]](https://github.com/apps/datahub-release-bot).

### What's Changed
* fix(files): resolve file downloads under the configured asset path prefix by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20687
* fix(ingest): lowercase MSSQL profile field paths with the schema by [@steve751](https://github.com/steve751) in https://github.com/datahub-project/datahub/pull/20072
* feat(timeline): add Change History support for pipelines, tasks, charts, dashboards, ML assets and other catalog entities by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20475
* test(ingest/airbyte): retry the abctl install and widen its timeout by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20719
* feat(ingest/odcs): show contract derivation, grain and description in DataHub descriptions by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20697
* feat(ingest/odcs): map ODCS v3.2 context and enum into descriptions by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20699
* test(ingest/grafana): pin images and check Grafana readiness over HTTP by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20723
* feat(graphql): add a Repository GraphQL type and UI entity by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20622
* feat(lineage): allow DataJob/DataFlow to link to a Repository in lineage by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20080
* refactor(ui): merge preview, analyticsDashboard, settings and lineage into V2 folders by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20467
* feat(ingest/glue): emit column-level lineage for Lake Formation resource links by [@NehaGslab](https://github.com/NehaGslab) in https://github.com/datahub-project/datahub/pull/20638
* feat(ingest): cap column transformation logic via DATAHUB_MAX_TRANSFORM_OPERATION_LENGTH by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20629
* fix(ingest/oracle): apply schema/table filters to V$SQL usage and match entity URN tiers by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20462
* fix(ingest/deps): raise setuptools floor to 84.1.0 for GHSA-xmj3-9gf7-h52w by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/20701
* feat(ingest): add Python 3.13 support by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20665
* fix(ingest/adf): mint per-pair sibling DataJobs for many-to-many activity fan-outs by [@brock-acryl](https://github.com/brock-acryl) in https://github.com/datahub-project/datahub/pull/19534
* fix(graphql): keep every column in batch tag and term writes by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20707
* feat(glossary): version glossary terms and keep the latest visible version current by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20631
* feat(glossary): change a term's lifecycle stage and create a new version from the UI by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20632
* docs(glossary): lifecycle stages and versioning in the Business Glossary guide by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20633
* fix(lifecycle): follow-ups to glossary lifecycle stages and versioning by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20682
* fix(ingest/airflow): use the Athena operator database as the default schema by [@DG47](https://github.com/DG47) in https://github.com/datahub-project/datahub/pull/20469
* fix(ci): match Linear SaaS Release label group casing in security scan sync by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/20734
* fix(ingest): only send system client credentials to the configured GMS by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/20717
* perf(gms): skip retention for writes that leave the aspect body unchanged by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20739
* refactor(search): move template search orchestration out of ESSearchDAO by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20745
* feat(ingest): ingest Databricks Genie Agents by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/20662
* fix(actions): propagate column-level glossary terms to downstream datasets by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19521
* docs: add v1.1.x hotfix release-note redirects, preserve query string by [@tylerjbarry](https://github.com/tylerjbarry) in https://github.com/datahub-project/datahub/pull/20746
* fix(ci): unblock Prefect Plugin tests under pytest 9.2 by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20755
* chore(i18n): backfill missing Spanish translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20593
* fix(ui/lineage): refetch data product and semantic model members after a time-range reset by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20414
* fix(forms): patch only the prompted structured property on prompt submission by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20688
* fix(ui/forms): drop values outside allowedValues from structured property prompt answers by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20689
* feat(ingestion/s3,ingestion/abs,ingestion/gcs): add .zip archive support to data lake connectors by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/17006
* fix(backend): consolidate backend fixes from the SaaS fork (part 3) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20510
* docs: split the upgrade guide out from the breaking-change history by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/20702
* docs(automations): document logical-model description sync for Snowflake and Databricks by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20769
* fix(smoke-test): stop policy toggles from leaking privileges across tests by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20413
* chore(i18n): backfill missing Brazilian Portuguese translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20594
* chore(i18n): backfill missing French translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20595
* chore(i18n): backfill missing Italian translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20596
* chore(i18n): backfill missing Norwegian Bokmål translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20597
* chore(i18n): backfill missing Swedish translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20598
* chore(i18n): backfill missing Hungarian translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20599
* chore(i18n): backfill missing Finnish translations (19 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20600
* chore(i18n): backfill missing Japanese translations (18 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20601
* chore(i18n): backfill missing Chinese (Taiwan) translations (18 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20602
* chore(i18n): backfill missing Russian translations (21 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20603
* fix(ingest): prefer the system JVM over jdk4py's bundled runtime by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/20772
* feat(testing): compare MCE golden files as MCPs by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20759
* fix(assertions): derive assertion status from latest run across result types by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20740
* feat(ingestion/dbt): ingest dbt contracts as DataHub Data Contracts by [@AdrianMachado](https://github.com/AdrianMachado) in https://github.com/datahub-project/datahub/pull/19441
* feat(search): cut Search V3 mapped fields by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20657
* test(search): add stage 2 default search-quality fixtures by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20748
* feat(search): null removed structured properties on restate by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20773
* feat(search): store ranking and stage 3 search template contracts by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20733
* fix(security): allow-list Java deserialization in embedded Hazelcast by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/20776
* ci(ui): warn on bundle byte overage, hard-fail composition only by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20780
* feat(search,lineage): opt-in hiding of non-primary dataset siblings and count-only lineage by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20452
* fix(security): bump netty, vert.x, reactor-netty, guava, snappy, protobuf, hadoop, google-api-client; harden image CA trust and Python floors by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/20753
* fix(upgrade): Fix a race condition in reindexing to avoid unnecessary retries by [@supradeep-datahub](https://github.com/supradeep-datahub) in https://github.com/datahub-project/datahub/pull/20768
* perf(timeline): batch-fetch aspects when quering an entity's timeline by [@supradeep-datahub](https://github.com/supradeep-datahub) in https://github.com/datahub-project/datahub/pull/20754
* feat(unity): include STREAMING_TABLE and MATERIALIZED_VIEW in lineage extraction by [@frelyf](https://github.com/frelyf) in https://github.com/datahub-project/datahub/pull/19569
* fix(ingest/protobuf): scope oneof comment lookup to the owning message by [@brbrown25](https://github.com/brbrown25) in https://github.com/datahub-project/datahub/pull/20614
* fix(ingest/snowflake): attach semantic views to existing containers by [@alokr-dhub](https://github.com/alokr-dhub) in https://github.com/datahub-project/datahub/pull/20258
* refactor(ingest/dbt): emit MCPs instead of MCEs by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20758
* fix(ingest): flag soft-removed config fields in generated schemas and docs by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20732
* chore(i18n): backfill missing German translations (16 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20591
* fix(data-products): let the newer catalog entity types be added to Data Products by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20470
* fix(executor): validate extra_pip_requirements before installing them by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20751
* fix(ingest/lookml): allow shared view files across models with same connection by [@k7ragav](https://github.com/k7ragav) in https://github.com/datahub-project/datahub/pull/18833
* fix(ui): propagate validator plugin error messages to the UI by [@rob-1019](https://github.com/rob-1019) in https://github.com/datahub-project/datahub/pull/16336
* test(auth): cover array-keyed roleMembership patches in the privilege validator by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20416
* feat(ingestion/langfuse): add Langfuse Connector source by [@jishanahmed-shaikh](https://github.com/jishanahmed-shaikh) in https://github.com/datahub-project/datahub/pull/19923
* fix(ingest/dbt): stop replaying superseded dbt test results as assertion run events by [@rob-1019](https://github.com/rob-1019) in https://github.com/datahub-project/datahub/pull/20530
* fix(entity): keep stored version when write hooks complete an unchanged aspect by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20749
* fix(search): allow searchTemplate flag without MANAGE_SYSTEM_OPERATIONS by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20807
* fix(ingest/probe): do not report a filter verdict that needs an unresolved container by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20774
* feat(java-sdk): send X-DataHub-Java-Sdk-Version header on RestEmitter requests by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20779
* fix(search): compare versioned structured property fields by the same id by [@rob-1019](https://github.com/rob-1019) in https://github.com/datahub-project/datahub/pull/20515
* docs(deploy): correct the GraphQL complexity limit default and document missing GraphQL env vars by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20418
* refactor(ingest): emit MCPs instead of MCEs in Feast, Mode, business glossary, Azure AD, Delta Lake, LDAP, SageMaker and Hive Metastore by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20785
* refactor(ingest/hive-metastore): drop duplicate viewProperties emission by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20815
* feat(ingest/snowflake): resolve external stage URLs via S3 path specs for lineage by [@alokr-dhub](https://github.com/alokr-dhub) in https://github.com/datahub-project/datahub/pull/17951
* docs(cloud): add v2.3.6 DataHub Cloud release notes by [@sachetansabhahit](https://github.com/sachetansabhahit) in https://github.com/datahub-project/datahub/pull/20818
* refactor(ingest): emit MCPs instead of MCEs in Looker, Postgres, Redash, Okta, Vertica and Superset/Preset by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20791
* refactor(ingest/glue): emit MCPs instead of MCEs by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20792
* fix(ingest/glue): recover view columns when Glue stores a dummy placeholder by [@NehaGslab](https://github.com/NehaGslab) in https://github.com/datahub-project/datahub/pull/20784
* fix(search): reuse the point-in-time across sliced scroll pages by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20820
* refactor(assertions): skip unmapped assertion result types by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20810
* refactor(ingest/sigma): check Data Model /spec shapes with pydantic models by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20168
* refactor(ingest/bigquery): partition discovery scan/probe + max_partition_id (stack 7/9) by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/19485
* test(ingest/langfuse): start the worker after web migrations finish by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20834
* fix(ui): show child Applications in the parent's Assets tab by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20420
* fix(timeline): resolve change-history actor to CorpUser display name by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20419
* fix(upgrade): complete legacy reindex against a sampled source count by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20836
* feat(timeline): complete Change History for glossary entities, deprecation and documentation by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20722
* feat(assertions): accept numeric result values in reportAssertionResult by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20831
* feat(search): rank Search V3 on shared labels by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20802
* feat(sdk): send numeric assertion result values when set by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20838
* fix(search): highlight quoted queries by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20839
* feat(search): let a Search V3 template override the search type by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20840
* refactor(ingest/tableau): emit MCPs instead of MCEs by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20793
* docs(agent-context): fix glossary-term tool name (add_terms, not add_glossary_terms) by [@tcconnally](https://github.com/tcconnally) in https://github.com/datahub-project/datahub/pull/18426
* docs: fix broken cross-reference and typos in docs by [@toyeshhm](https://github.com/toyeshhm) in https://github.com/datahub-project/datahub/pull/19706
* docs(mcp): add self-hosted terminal smoke test by [@ajanaku1](https://github.com/ajanaku1) in https://github.com/datahub-project/datahub/pull/19089
* docs: fix two stale setup prerequisites (self-hosted MCP token, quickstart ports) by [@Aaaaarin](https://github.com/Aaaaarin) in https://github.com/datahub-project/datahub/pull/19052
* fix(ingest/hive-metastore): type Presto view columns via the shared Trino type conversion by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20830
* feat(airflow): add schedule extraction for DAGs and update test cases… by [@NehaGslab](https://github.com/NehaGslab) in https://github.com/datahub-project/datahub/pull/20101
* fix(ingest/deps): floor pyasn1 at 0.6.5 for CVEs by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/20845
* docs: add robots.txt by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/20860
* fix(ingest/probe): refuse session state, model calls and sequences in probe SQL by [@treff7es](https://github.com/treff7es) in https://github.com/datahub-project/datahub/pull/20856
* perf(ingest/datalake): precompile PathSpec glob matchers on the listing hot path by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/18294
* chore(ingest): bump sqlglot to 30.22.0 by [@treff7es](https://github.com/treff7es) in https://github.com/datahub-project/datahub/pull/20267
* feat(ingest/dbt): support Dremio as a dbt target platform by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20821
* feat(): Adding certification user guide + updating Context docs for GA by [@jjoyce0510](https://github.com/jjoyce0510) in https://github.com/datahub-project/datahub/pull/20814
* perf(frontend): avoid duplicate graphql codegen in gradle build by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20855
* test(ingest/dremio): expect column lineage for paths over 3 parts by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20871
* fix(ingest/dremio): keep query lineage from resurrecting dropped tables and stale view edges by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20824
* fix(ingestion): extend gold-connector unit coverage and fix the connector bugs it surfaced by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20777
* docs(context): use standard release stage tags on Context guides by [@jjoyce0510](https://github.com/jjoyce0510) in https://github.com/datahub-project/datahub/pull/20873
* docs(ingest): document all recipe fields and pipeline_name uniqueness by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20833
* feat(search): stash stage matched fields separately from highlights by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20887
* perf(web): defer GraphQL document parsing until first use by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20750
* fix(graphql): align document field resolvers with other entities by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20874
* ci: record a Pages deployment for master commits that skip the frontend build by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20812
* fix(search): isolate cached search handlers by field metadata by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20896
* fix(cli/datapack): refetch data files when the pack index changes by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20811
* fix(ui): target entity sidebar onboarding steps by stable tab keys by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20639
* feat(ui): show remove relationship button in compact view by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20862
* refactor(ui): move non-duplicate entity and domain files into v2 folders by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20485
* refactor(ui): move V1 code used only by the old ingestion and search screens into their respective folders by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20771
* perf(pre-commit): batch spotless hooks into one gradle invocation by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20854
* refactor(ui): merge V1 entity types, utils and constants into their V2 versions by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20788
* refactor(ingest/sql): emit MCPs instead of MCEs in the SQLAlchemy base by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20794
* perf(docker): stage minimal frontend build context and split bake spec generation by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20857
* fix(build): generate Git metadata from linked worktrees by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20853
* perf(docker): avoid duplicate gms layers; create datahub user in base stage by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20858
* test(ingestion): cover _profiling_pool_class at the base level by [@Yarmoluk](https://github.com/Yarmoluk) in https://github.com/datahub-project/datahub/pull/20741
* fix(backend): consolidate backend fixes from the SaaS fork (part 1) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20444
* fix(backend): consolidate backend fixes from the SaaS fork (part 2) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20465
* fix(backend): consolidate backend fixes from the SaaS fork (part 4) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20563
* refactor(ui): switch V2 screens to V2 components and remove V1 entity, domain and glossary folders by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20829
* docs(cloud): document actionRequestNote in Action Request status change event by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20799
* refactor(ui): converge alchemy-components with the Cloud fork by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20790
* fix(ui): keep Button label visible after loading ends in Firefox by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20786
* perf(dev): narrow datahub-dev rebuild and skip hazelcast join wait by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20861
* chore(i18n): align translations with DataHub Cloud and fix sidebar entity-type plurals by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20607
* fix(ui): identify entity sidebar tabs by stable keys by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20641
* feat(ingest/doris): ingest table and column comments from information_schema by [@willchen-pixel](https://github.com/willchen-pixel) in https://github.com/datahub-project/datahub/pull/20117
* feat(ingest/aws-messaging): register SQS, SNS, Lambda and EventBridge platforms by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20760
* feat(ingest/odcs): set the contract's domain on its logical datasets by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20917
* fix(ingest/dremio): don't duplicate the database in source_mappings upstream URNs by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20910
* fix(ingest/dremio): align remaining source_mappings URNs with target connectors by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20915
* feat(ingest/sqs): add SQS source with dead-letter queue lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20761
* feat(ingest/sns): add SNS source with subscription lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20762
* fix(validation): report structured property privilege denials as authorization errors by [@rob-1019](https://github.com/rob-1019) in https://github.com/datahub-project/datahub/pull/20606
* fix(ui): show decommission date in deprecation change history entries by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/20933
* feat(executor): pass --dry-run and --preview through to ingestion runs by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/20893
* test(search): give each hybrid rerank test its own executor by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/20901
* feat(search): check structured property index fields against SQL by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20775
* fix(auth): require Manage Policies to attach a role to an invite token by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20872
* feat(search): make the V3 fill create-only and tombstone hard deletes by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20925
* ci: skip exact-hit uv and yarn cache saves by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20926
* ci: make dependency cache warmup write both backends and PR jobs restore-only by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20927
* fix(ui): label Dashboard/Chart summary section "Owner" instead of "Created By" by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19888
* refactor(homepage): centralize home module list-size constants by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19805
* build(gradle): use the Depot remote build cache on every Depot runner by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20928
* test(ingest/sql-parsing): guard UNNEST column lineage over deep CTE graphs by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/20817
* chore(i18n): backfill missing Chinese (China) translations (18 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20592
* docs(cloud): add v2.4.0 DataHub Cloud release notes by [@sachetansabhahit](https://github.com/sachetansabhahit) in https://github.com/datahub-project/datahub/pull/20911
* fix(zdu): tolerate unknown entity types, aspects and references after a rollback by [@gdatahub](https://github.com/gdatahub) in https://github.com/datahub-project/datahub/pull/20280
* feat(ingestion): add server embeddings and reusable document embedding pipeline by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/20935
* fix(groups): rank group search by relevance instead of creation time by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/20832
* feat(ui): resizable entity sidebar and side panels, unified page spacing by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/20938
* ci: install Java, Python, Gradle and Node through one setup-toolchain action by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/20968
* feat(analytics): record UI language changes from Settings by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20982
* feat(lite): add versioned reads and atomic conditional writes by [@alexsku](https://github.com/alexsku) in https://github.com/datahub-project/datahub/pull/20955
* feat(alchemy): add Skeleton and Divider components by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/20991
* docs(cloud): add v2.4.1 DataHub Cloud release notes by [@askumar27](https://github.com/askumar27) in https://github.com/datahub-project/datahub/pull/21003
* fix(ingest/dbt): stop exposures from restamping dashboardInfo by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20998
* test(e2e-playwright): replace fixed waits in search, browse and lineage tests by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/20959
* fix(ui): hide soft-deleted glossary terms and tags from asset labels by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19885
* refactor(ingestion): remove old ingestion UI and its feature flags by [@rajatoss](https://github.com/rajatoss) in https://github.com/datahub-project/datahub/pull/20918
* chore(web-react): forbid src/app and generated GraphQL imports in alchemy-components by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20909
* test(e2e-playwright): replace fixed waits in document tests with real wait conditions by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/20958
* refactor(web-react): move ModalContext into alchemy-components Modal by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20970
* refactor(web-react): use alchemy spinner in FileNode loading state by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20971
* refactor(web-react): add alchemy CronBuilder that owns react-js-cron styles by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20922
* refactor(web-react): remove src/app imports from alchemy Avatar and AvatarStack by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/20972
* fix(ui): add and update component stories and fix storybook build by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20973
* feat(ingest/aws-messaging): Glue Schema Registry schemas and SNS-to-SQS column lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20764
* feat(ingest/aws-messaging): Lambda, EventBridge, Pipes and Firehose lineage for SQS and SNS by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20763
* fix(bigquery): aggregate row count and size across shards of a collapsed sharded table by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20376
* fix(dataproduct): do not treat the first dataProductProperties write as a rename by [@yjyspree](https://github.com/yjyspree) in https://github.com/datahub-project/datahub/pull/20851
* feat(ingest/aws-messaging): S3 event notification lineage for SQS and SNS by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20765
* feat(ui): show tag icon in tag pills instead of color dot by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/20992
* feat(ingest/aws-messaging): producer lineage from CloudTrail Lake for SQS and SNS by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20766
* fix(search): build structured property index mappings from their definitions by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/20904
* feat(graphql): add common interfaces for shared entity fields by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21036
* feat(searchV3): searchV3 migration of non-entity indices by [@RyanHolstien](https://github.com/RyanHolstien) in https://github.com/datahub-project/datahub/pull/21052
* refactor(airflow): send MCPs instead of MCEs from hooks, operator and example DAG by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20825
* fix(cli): bump untested Python version warning threshold to 3.14 by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/21068
* fix(ingest): make StatefulIngestionConfigBase a ConfigModel by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20957
* fix(consistency): retry the system-metadata scroll before failing a consistency scan by [@Ashish37-sh](https://github.com/Ashish37-sh) in https://github.com/datahub-project/datahub/pull/21049
* docs(cloud): add v2.4.2 DataHub Cloud release notes by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/21072
* fix(ingest/kafka): publish MCEs as MCPs from the Kafka emitter by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/20962
* fix(ui): keep search results visible when a document is the highlighted result by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21050
* test(playwright): keep the entity hover card from blocking Update in the views value picker by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21047
* fix(telemetry): send Mixpanel events from a background thread by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/20950
* feat(analytics): track micro frontend page views and remote load outcomes by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/20980
* fix(ui): alchemy schema filter menu and narrower default Navigate sidebar by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21085
* chore(flags): enable flags that should be enabled by default by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/18875
* refactor(ui): select shared fields through common GraphQL interfaces by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21056
* fix(ingestion): require execute permission to schedule ingestion sources by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/20939
* feat(search): share the Search V3 writer and ranking hook by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/20983
* docs(analytics): document analytics dashboards by [@manuelawei8](https://github.com/manuelawei8) in https://github.com/datahub-project/datahub/pull/21016
* docs(remote-executor): the ingestion-log GC is on by default by [@rajatoss](https://github.com/rajatoss) in https://github.com/datahub-project/datahub/pull/21022
* fix(ingest/microstrategy): dataset folders, grid names, report formulas, sqlparse, personal folders by [@javabrett](https://github.com/javabrett) in https://github.com/datahub-project/datahub/pull/19758
* fix(ingest/dbt): map each list item in meta_mapping to its own tag or term by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21097
* fix(docs-website): reduce Vercel build peak memory to avoid OOM kills by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21103
* feat(ingest/github-documents): map OKF frontmatter to an okfProperties aspect and native metadata by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21101
* fix(auth): apply GraphQL assertion privileges to OpenAPI and Rest.li writes by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20899
* docs(ingest/snowflake): replace unsupported bulk grant on pipes by [@cclaude-datahub-project](https://github.com/cclaude-datahub-project)[bot] in https://github.com/datahub-project/datahub/pull/21110
* feat(ingest/qlik-sense): add Qlik Sense Enterprise on Windows and load-script lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20369
* perf(ingest/qlik-sense): read Qlik Sense apps in parallel by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21055
* fix(executor): quote the run's reported peak memory in the OOM error by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20803
* feat(ingest/qlik-sense): skip unchanged on-prem apps with stateful ingestion by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21060
* feat(ingest/qlik-sense): emit chart input fields by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21075
* fix(ingest): declare fastavro for S3 profiling and tzdata for Databricks by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/21122
* fix(graphql): ignore soft-deleted assertions when computing asset health by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20038
* refactor(ingest/kafka): hoist catalog include_tags/business_metadata to shared base by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/19434
* fix(ingest/datahub-documents): guard Markdown partitioning against CVE-2019-25781 by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21125
* feat(ingest/qlik-sense): map preceding LOAD field names onto SQL columns by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21076
* chore(test): Update test weights from CI runs (2026-11-09) by [@github-actions](https://github.com/github-actions)[bot] in https://github.com/datahub-project/datahub/pull/21109
* fix(ci): update assignment config in PR-to-Linear routing by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/20934
* fix(ingest/sql-parsing): stop temp-table lineage from exhausting memory by [@rajatoss](https://github.com/rajatoss) in https://github.com/datahub-project/datahub/pull/20969
* fix(ingest/unity): use the external schema's field paths in federation column lineage by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20921
* docs(managed-datahub): list only supported Remote Executor versions in v2.4.0 release notes by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21151
* feat(ingest/qlik-sense): give app data model tables their own Qlik Table subtype by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21077
* feat(ui/ingest): add Qlik Sense recipe form by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21100
* feat(ingest/looker): map LookML projects to their platform instances by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21107
* fix(ingest/lineage-file): don't duplicate upstream edges with preserve_upstream by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21113
* fix(ingest/dremio): match schema_pattern against the schema path on Enterprise and Cloud by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21114
* refactor(openapi): move GC execution-request scroll and OpenApiClient to OpenAPI v3 by [@vasavimadhurima96](https://github.com/vasavimadhurima96) in https://github.com/datahub-project/datahub/pull/20953
* feat(ingest/bigquery): profiler core rewrite + BigQueryProfilingConfig by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/19486
* refactor(web-react): move isPresent and urlUtils to src/utils, add react-error-boundary by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21029
* refactor(web-react): remove the app ErrorBoundary import from alchemy Tabs by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21027
* fix(ui): hide the expand arrow on hierarchy tree nodes that loaded no children by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20932
* feat(graphql): consolidate shared GraphQL helpers with the SaaS fork (part 5) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21112
* fix(ingest/dremio): don't advance the query time window after a failed job-history fetch by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20868
* feat(ingestion/tableau): optionally ingest inherited field descriptions by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20770
* feat(metadata-utils): add EnvironmentUtils.parseListArgs for repeated upgrade args (part 6) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21115
* refactor(web-react): remove src/app imports from alchemy Select by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21031
* fix(auth): authorize changes to an entity's platform instance by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20364
* docs(readme): add UTM tags to marketing links by [@tylerjbarry](https://github.com/tylerjbarry) in https://github.com/datahub-project/datahub/pull/21088
* test(ingest): make Oracle query-usage and MySQL row-estimate tests deterministic by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/21120
* fix(ingest/sql-aggregator): bound memory when generating lineage for hot downstream tables by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20743
* feat(openapi): allow authenticated registry reads with an admin-only opt-out by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21162
* refactor(graphql): wire incident entity resolvers from HasIncidents by [@AdrianMachado](https://github.com/AdrianMachado) in https://github.com/datahub-project/datahub/pull/19395
* perf(bigquery): set an explicit page size when listing tables by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20378
* test(boot): per-process boot tests for GMS, MAE/MCE consumers and system-update by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20990
* test(graphql): assert every root field of the production engine has a resolver by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20988
* test(gms): real Spring context tests for retention, update-indices and Cassandra factories by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21013
* test(gms): real Spring context tests for throttle, admin client, search and telemetry factories by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21010
* test(graphql): check root glossary queries against the sidebar scroll on a real index by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21012
* test(kafka): golden tests for Kafka and schema-registry client properties by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21011
* ci(codecov): informational wiring component and datahub-frontend Java coverage upload by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20989
* test(gms): ratchet telescoping and null-forwarding constructors by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20986
* fix(wiring): drop duplicate ES config bean, scope Es8SemanticSearchIT to testEs8, test Cleanup context by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21015
* test(openapi): require a request body on mappings that declare consumes by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20985
* refactor(search): give V2MappingsBuilder a single constructor by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21004
* fix(ingest/csv-enricher): add empty csv-enricher plugin extra by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21163
* fix(test): repair master test build after V2 settings/mappings and async telemetry changes by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21170
* feat(ingest/bigquery): external-table partition profiling by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20348
* build(test): wiring ratchet for Spring configuration classes by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20984
* build(test): fail Gradle test tasks that run no tests by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/20987
* test(gms): assert wiring behaviour in the GMS Spring context tests by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21005
* test(gms): real Spring context tests for six high-escalation factories by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21006
* fix(graphql): wire or remove schema fields that had no resolver by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21007
* test(search): pin V3 partial-ngram mappings to the V3 search client by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21014
* feat(ui): add row grouping, nested rows and virtualization to the alchemy Table by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21161
* docs(cloud): add v2.4.3 DataHub Cloud release notes by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21176
* perf(graphql): Improve performance of GraphQL instrumentations by [@supradeep-datahub](https://github.com/supradeep-datahub) in https://github.com/datahub-project/datahub/pull/20590
* ci: add advisory docs impact check for pull requests by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/21152
* docs: add Product Tours links to README and docs site by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/20375
* fix(backend): consolidate backend fixes from the SaaS fork (part 7) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21118
* fix(graphql): consolidate GraphQL fixes from the SaaS fork (part 8) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21121
* refactor(web-react): decouple alchemy Editor from app code via an app wrapper by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21081
* feat(ingestion/hightouch): adding hightouch ingestion connector by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/15427
* fix(ingest/lineage-file): skip emit when stored upstream lineage is unreadable by [@CodewithJha](https://github.com/CodewithJha) in https://github.com/datahub-project/datahub/pull/21181
* fix(ingest/dremio): match pushed schema_pattern the way AllowDenyPattern does by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20849
* refactor(web-react): move SelectItemPopover out of alchemy into sharedV2 by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21034
* refactor(web-react): move LineageCard story next to the component by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21032
* fix(ingest/airflow-plugin): use the Airflow 3 DAG route by [@33modeling](https://github.com/33modeling) in https://github.com/datahub-project/datahub/pull/20354
* chore(web-react): drop fixed alchemy files from the app-import allowlist by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21028
* fix(ingest/unity): deny information_schema when the recipe sets no schema_pattern by [@cclaude-datahub-project](https://github.com/cclaude-datahub-project)[bot] in https://github.com/datahub-project/datahub/pull/21172
* refactor(web-react): remove src/app imports from alchemy Timeline by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21025
* fix(ingest/deps): bump unstructured to 0.27.37 to lift the filelock&lt;4 cap by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21183
* refactor(web-react): move IncidentStagePill and IncidentPriorityLabel out of alchemy by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21033
* feat(model): editable primary keys for datasets without source key constraints by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20526
* fix(lineage): fail visibly instead of hanging when a lineage fetch stalls by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19852
* fix(search): remove the opt-in non-primary sibling hiding setting by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/21095
* fix(ingest): add AllowDenyPattern.with_deny and stop mutating patterns in place (unity, snowflake, pulsar) by [@cclaude-datahub-project](https://github.com/cclaude-datahub-project)[bot] in https://github.com/datahub-project/datahub/pull/21184
* fix(lineage): batch the sibling group walk for count-only lineage by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/21096
* fix(metrics): key semantic models by URN in Apollo cache by [@ani-malgari](https://github.com/ani-malgari) in https://github.com/datahub-project/datahub/pull/21177
* fix(ingest): declare tzdata for data-lake file profiling by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/21167
* fix(test): keep SchemaRegistryControllerTest port bound until Jetty takes it over by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21134
* test(ingest): move test_graph_helpers into tests/unit so CI runs it by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21123
* test(java-sdk): run EntityClientGet integration test in CI by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21124
* test(java-client): run TestNG-only datahub-client tests by porting them to JUnit 4 by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21126
* fix(ml): register an mlModelProperties patch template by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21127
* refactor(gms): drop unused injected params from UpdateIndicesServiceFactory by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21133
* fix(throttle): pass MetricUtils to the Kafka and pgQueue throttle sensors by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21135
* fix(deps): netty-tcnative 2.0.84 and filelock 4.2.1 CVE fixes by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21174
* fix(throttle): keep refreshing Kafka lag when a topic has no committed offsets by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21131
* fix(kafka): use producer security protocol for the admin client in split producer/consumer config by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21141
* fix(throttle): stop throttle sensors when the Spring context closes by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21139
* fix(auth): skip jar check for disabled auth plugins by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21130
* test: run JUnit 5 classes stranded in TestNG modules and guard against new ones by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21128
* fix(upgrade): register no-op kafkaEventProducer so Cleanup and LoadIndices boot by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21136
* fix(timeline): emit change events when a business attribute is replaced by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21165
* fix(gms): trim cassandra.hosts entries and skip blank ones by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21138
* test(registry): add entity registry parity test by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21008
* build(deps): bump org.json to 20260814 (CVE-2026-59171) by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21201
* fix(ingest/github-documents): make OKF import opt-in and remove server guessing by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21159
* fix(kafka): apply MSK IAM configuration to the Kafka admin client by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21142
* fix(build): run TestNG classes whose tests are only inherited from an abstract base by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21140
* fix(ingest/gc): report failed hard deletes against their urn instead of raising KeyError by [@yjyspree](https://github.com/yjyspree) in https://github.com/datahub-project/datahub/pull/19770
* feat: use the correct privileges for create actions in glossary by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21188
* chore(ui): remove unused frontend dependencies by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21024
* test(ui): migrate hook tests off [@testing-library](https://github.com/testing-library)/react-hooks by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21074
* fix(docs): show Hightouch logo instead of Ramp on integrations page by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21205
* fix(glossary): don't add the creator as owner of a new term version that inherits owners by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21117
* build(deps): bump actions/create-github-app-token from 3.1.1 to 3.3.0 by [@dependabot](https://github.com/dependabot)[bot] in https://github.com/datahub-project/datahub/pull/20979
* fix(auth): stop sharing MessageDigest across threads in SecretService by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21209
* build(deps): bump actions/stale from 10.2.0 to 11.0.0 by [@dependabot](https://github.com/dependabot)[bot] in https://github.com/datahub-project/datahub/pull/20975
* build(deps): bump reviewdog/action-actionlint from 1.71.0 to 1.81.1 by [@dependabot](https://github.com/dependabot)[bot] in https://github.com/datahub-project/datahub/pull/20974
* fix(test): migrate remaining hook tests off [@testing-library](https://github.com/testing-library)/react-hooks by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21211
* feat(ingestion): add option to disable Kafka schema auto-registration by [@ppiont](https://github.com/ppiont) in https://github.com/datahub-project/datahub/pull/15396
* feature/harmonize-the-environment-filter by [@mihai103](https://github.com/mihai103) in https://github.com/datahub-project/datahub/pull/16457
* test(e2e-playwright): replace fixed waits in welcome modal tests by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21026
* test(e2e-playwright): replace fixed waits in mutation and governance tests by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21070
* fix(views): source View builder platform filter from the platform facet aggregation by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/19886
* feat(WIF): replace static Anthropic API key with Claude workload iden… by [@nishantnitc](https://github.com/nishantnitc) in https://github.com/datahub-project/datahub/pull/21216
* refactor(web-react): move the avatar EntityType mappers out of alchemy by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21190
* test(mcp): keep the list_incidents query in step with HasIncidents by [@AdrianMachado](https://github.com/AdrianMachado) in https://github.com/datahub-project/datahub/pull/19396
* perf(bigquery): stream dataset columns into a file-backed dict to avoid OOM by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20381
* chore(bigquery): log query result download separately from job completion by [@steve751](https://github.com/steve751) in https://github.com/datahub-project/datahub/pull/20398
* feat(sdk): add DataHubGraph.add_structured_property_values by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/21087
* fix(ui): use Mulish as antd's base font so portaled overlays match the app by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21224
* test(playwright): edit documentation across core entity types by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21039
* feat(ui): move schema tables and incidents onto the alchemy Table by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21173
* perf(graphql): batch parentContainers ancestor walks instead of one task per entity by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21227
* fix(auth): return 503, not 401, when the token store cannot be read by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21226
* fix(sql-parsing): interrupt sqlglot optimize when the lineage timeout expires by [@steve751](https://github.com/steve751) in https://github.com/datahub-project/datahub/pull/20400
* feat(cli): named connection profiles (--profile, datahub profile) by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21214
* docs(rfc): CLI profile management by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/15918
* fix(ci): use the run's own images for Playwright on docker-unified workflow_dispatch by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21217
* ci(e2e-playwright): add the Playwright P0 tier for PRs by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21221
* feat(bigquery): copy partition column stats onto the full-table profile by [@steve751](https://github.com/steve751) in https://github.com/datahub-project/datahub/pull/20458
* perf(retention): bound keyset cursor on urn by [@sergeich](https://github.com/sergeich) in https://github.com/datahub-project/datahub/pull/20919
* feat(ingest/qlik-sense): Qlik Cloud table and column lineage from the lineage graph by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21186
* fix(ingest/postgres): one unreachable database aborted the whole multi-database run by [@cclaude-datahub-project](https://github.com/cclaude-datahub-project)[bot] in https://github.com/datahub-project/datahub/pull/21180
* feat(ingest/qlik-sense): trace on-prem QVD lineage from load scripts by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21191
* fix(role): support soft delete and clean up references on hard delete by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20589
* feat(ingest/qlik-sense): model Qlik apps like Tableau workbooks and show them in lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21192
* feat(data-products): use privileges to gate actions on data products like edit and delete by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/20865
* fix(datahub-dev): keep shell-env and smoke tests on the worktree instance under DATAHUB_PROFILE by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21245
* feat(smoke-test): smart test selection for pytest smoke tests (shadow mode) by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21213
* feat(ingest/qlik): option to ingest apps without their sheets and charts by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21207
* chore(ui): replace or upgrade React libraries that block React 19 by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21035
* feat(ingest/qlik): lineage from files on Azure Storage, S3 and GCS by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21215
* test(playwright): fail when a raw URN, GUID or URL escape is rendered as text by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21040
* fix(deps): bump ZooKeeper to 3.8.8 for CVE fixes by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21257
* feat(ingest/qlik): put on-prem QVDs in folder containers by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21219
* feat(ingest/qlik): script_variables for load script variables the connector can't read by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21228
* ci(publish): publish only GA Java artifacts via JReleaser Central Portal bundle by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21246
* fix(ingest/gc): keep soft-deleted containers that still have children by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21155
* fix(ingest/glue): keep brackets and dots in column names for column lineage by [@NehaGslab](https://github.com/NehaGslab) in https://github.com/datahub-project/datahub/pull/21212
* docs(agent-context): add GitHub Copilot guide by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21254
* test(graphql): sweep resolver authorization with a no-privilege actor by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21009
* feat(ingest/s3): ingest several AWS accounts from one recipe by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21157
* docs: move Use Docs with AI Tools from Getting Started to Community by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/21265
* docs(features): reorganize Features sidebar section by [@jjoyce0510](https://github.com/jjoyce0510) in https://github.com/datahub-project/datahub/pull/21262
* feat(ui): add alchemy FilterBar component by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21271
* feat(dev): standalone embedded OpenSearch for Docker-free local stacks by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21261
* feat(pgqueue): select an in-memory queue store via configuration by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21259
* feat(ingest/spark): upgrade OpenLineage to 1.55.0 by [@MSDehghan](https://github.com/MSDehghan) in https://github.com/datahub-project/datahub/pull/20404
* fix(docs): show Langfuse logo and AI+ML type on integrations page by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21270
* feat(dev): Docker-free local GMS launcher on H2, in-memory pgqueue and embedded OpenSearch by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21275
* fix(pre-commit): run actionlint without requiring Docker by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21284
* feat(dev): add Docker-free local mode to datahub-dev with per-instance CLI profiles by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21286
* chore(test): Update test weights from CI runs (2026-11-16) by [@github-actions](https://github.com/github-actions)[bot] in https://github.com/datahub-project/datahub/pull/21290
* chore(release): pin CLI 1.7.0.19 and publish v1.9.0 upgrade notes by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/21291
* feat(dev): serve the React UI in datahub-dev local mode through Vite lite mode by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21287
* build(deps): bump amannn/action-semantic-pull-request from 6.1.1 to 6.1.2 by [@dependabot](https://github.com/dependabot)[bot] in https://github.com/datahub-project/datahub/pull/21240
* fix(quickstart): restore quickstart compose file key order by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/21294
* docs: update Otto FAQ now that Herald is retired by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/20377
* fix(ingest/deps): upgrade locked opentelemetry-api, soupsieve for CVEs by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21280
* docs(smoke): document which pull requests run the pytest p0 tier by [@sachetansabhahit](https://github.com/sachetansabhahit) in https://github.com/datahub-project/datahub/pull/21293
* build(web-react): upgrade TypeScript to 6.0 and typescript-eslint to v8 by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21080
* feat(web-react): render mention chips in the read-only Editor by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21185
* fix(ingest/bigquery): time out BigQuery requests that get no reply by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21079
* feat(ingest/powerbi): add workspace_apis metadata mode and definition-based enrichment by [@brock-acryl](https://github.com/brock-acryl) in https://github.com/datahub-project/datahub/pull/20842
* feat(ui): show department and manager on user profile by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21310
* feat(ingest/elasticsearch): support AWS IAM (SigV4) authentication by [@brock-acryl](https://github.com/brock-acryl) in https://github.com/datahub-project/datahub/pull/20654
* test(playwright): add and remove a tag across core entity types by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21041
* test(playwright): add and remove a glossary term across core entity types by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21042
* fix(ingest/unity): use stored column names in column lineage by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21156
* fix(ingest/azure-ad): request accountEnabled so disabled users are marked suspended by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21311
* feat(ingest/sac): resolve S/4HANA live model lineage to CDS views on a new s4hana platform by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21320
* feat(ui/ingest): add tiles for every connector and regroup source categories by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21312
* feat(ui): alchemy menu custom items, lazy popover content and shared entity select options by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21229
* perf(ingest/datalake): cache Azure clients, enlarge the AWS pool, and fix stale S3 clients by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/18295
* feat(ingest/sac): add system_type_mapping for unmapped connection types by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21322
* fix(ingest/doris): push information_schema comment filter down for external catalogs by [@willchen-pixel](https://github.com/willchen-pixel) in https://github.com/datahub-project/datahub/pull/20482
* fix(ui): load dev JSON themes through import.meta.glob by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21292
* fix(ingest/snowflake): use refresh time for materialized view lastModified by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21147
* docs(cloud): add v2.4.4 DataHub Cloud release notes by [@askumar27](https://github.com/askumar27) in https://github.com/datahub-project/datahub/pull/21355
* fix(search): keep OR filters at parent scope in OpenSearch kNN by [@alexsku](https://github.com/alexsku) in https://github.com/datahub-project/datahub/pull/21283
* fix(ingest/dbt,unity): mark materialized views, dynamic tables and streaming tables as materialized by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21298
* feat(dev): run the embedded OpenSearch as 2.x or 3.x by [@shirshanka](https://github.com/shirshanka) in https://github.com/datahub-project/datahub/pull/21327
* feat(CI): use the runner's Node instead of downloading it in Gradle by [@nishantnitc](https://github.com/nishantnitc) in https://github.com/datahub-project/datahub/pull/21285
* fix(ingest): make checkLockFile independent of the uv version by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21364
* perf(web-react): batch, defer and slim the read-only mention chip fetches by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21247
* test(playwright): set and remove the domain across core entity types by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21043
* feat(dev): let debug containers use the host AWS and GCP sessions by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21272
* fix(ui): show the expand caret on nested structured properties by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21358
* fix(ui/ingest): show Test Connection for YAML-only sources and guard tile docs links and recipes by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21357
* docs(ingest/snowflake): setup grants omit procedure privileges by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/21365
* fix(ui): link read-only mention chips to the entity and keep task checkboxes checked by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21325
* test(playwright): check the profile page renders across core entity types against real GMS by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21094
* test(playwright): mark deprecated and undo it across core entity types against real GMS by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21093
* test(smoke): replace fixed waits so smoke and Playwright CI finish faster by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21331
* fix(ingest): mask URL-encoded and sqlalchemy_uri-embedded passwords in logs by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/21248
* fix(graph): return membership total for count-0 reads by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21326
* fix(ingest/cube): align Metadata API response models with Cube API contract by [@michaelmartin99](https://github.com/michaelmartin99) in https://github.com/datahub-project/datahub/pull/18928
* fix(ingest/sigma): recover Data Model column lineage to a sibling /lineage omits by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20180
* fix(ingest/cube): accept Metadata API joins keyed by cube by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21304
* feat(ingest/unity): ingest Unity Catalog volumes as containers by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/20193
* fix(ingest/confluence): keep mentions, link targets and macro text in page content by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21308
* feat(ingest/sigma): look up a Data Model table its /lineage omits by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20415
* test(ingest/oracle): retry TCPS setup, log the failing step and fail fast by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21373
* fix(ingest): run the bootstrapped system sources on the bundled CLI by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/20698
* fix(ingest/confluence): stop stale removal deleting pages a run failed to list by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21309
* feat(ingest/sigma): read a self-referencing chart column's upstream from /schema by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20508
* fix(ui): show real member count and members in group hover card by [@annadoesdesign](https://github.com/annadoesdesign) in https://github.com/datahub-project/datahub/pull/21196
* feat(ingest/cube): support private cubes in Cube Cloud Metadata API lineage by [@MikeNitsenko](https://github.com/MikeNitsenko) in https://github.com/datahub-project/datahub/pull/20588
* fix(search): Search V3 query, mapping, and reindex fixes ahead of default-on by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21144
* feat(search): add the semantic search template contract and read keywordRerank templates by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21359
* fix(docker): refresh Wolfi packages to pick up OpenJDK 25.0.5.1 by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21379
* fix(ingest/vertexai): validate env in platform_instance_map by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21363
* feat(executor): use bundled venvs when dependency resolution is disabled by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21382
* feat(search): add the embedding profile registry and semantic template gates by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21374
* fix(cli): normalise the GMS URL on the client config, not only in the emitter by [@javabrett](https://github.com/javabrett) in https://github.com/datahub-project/datahub/pull/20549
* feat(data-products): hide sub-products module when there are no child data products by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21255
* refactor(ingest/confluence): split the source into a typed client, crawler and document builder by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21313
* feat(search): execute keywordRerank search templates by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21375
* feat(gms): let an extension add exact paths that skip authentication and rate limiting by [@Dutt23](https://github.com/Dutt23) in https://github.com/datahub-project/datahub/pull/21388
* feat(ingest/azure-ad): ingest department, company and extra user properties by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21315
* fix(ui): rank data products sidebar search results by relevance by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21302
* fix(docs-website): install Node 22 in the Vercel setup script by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/21398
* fix(ingest/masking): wrap existing handler streams in place by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/21166
* docs(cloud): add v2.4.5 DataHub Cloud release notes by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21396
* fix(ingest/cube): validate Metadata API entities one at a time by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21378
* docs: add 1.8.0, 1.4.0 and 1.2.0 to the archived versions dropdown by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/21394
* docs(automations): note that Databricks description sync to views needs view ownership by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21399
* fix(ui): remove an asset from one application only by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21404
* feat(data-products): block deleting a parent data product with children by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21367
* fix(ingest/powerbi): resolve both arms of an M if expression independently by [@naeemdh](https://github.com/naeemdh) in https://github.com/datahub-project/datahub/pull/21372
* test(agent): use placeholder credentials in the redaction tests so the secret scanner passes by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21106
* ci(smoke): cut fixed pytest batches to 2 for p0 and 5 for full suite by [@sachetansabhahit](https://github.com/sachetansabhahit) in https://github.com/datahub-project/datahub/pull/21415
* fix(gms): accept getTimeseriesAspectValues requests without a limit by [@jams4code](https://github.com/jams4code) in https://github.com/datahub-project/datahub/pull/21369
* fix(ui): wrap long rich-text structured property values by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21381
* fix(ui): explain why bulk edit actions are disabled by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21306
* feat(search): execute combine: vector template rungs by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21380
* feat(ingest/sigma): add Data Model union column lineage from /spec by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20182
* feat(ingest/sigma): give a Data Model column with no ref its warehouse lineage by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20466
* feat(search): ship keywordRerank fulltext and semantic vector templates by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21389
* fix(graphql): apply listPolicies orFilters as OR of AND conditions by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21412
* feat(graphql): siblingGroups query for a dataset's sibling group by [@JohnRTurner](https://github.com/JohnRTurner) in https://github.com/datahub-project/datahub/pull/21116
* feat(search): scope template rungs to entity types and evaluate route conditions by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21390
* fix(search): allow Search V3 semantic reads on OpenSearch 2 by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21410
* fix(search): decide a rung's document rerank from the types it searches by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21431
* feat(search): serve vector rungs through a vector store interface by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21392
* docs(cloud): add v2.3.7 DataHub Cloud release notes by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21427
* feat(search): find documents similar to a URN with a similarity template by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21391
* fix(ingest/vertexai): fix platform instance URNs in aspects and flows by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21384
* fix(ingest/sql-parsing): treat COPY loads as writes, skip GRANT lineage by [@alokr-dhub](https://github.com/alokr-dhub) in https://github.com/datahub-project/datahub/pull/21023
* fix(ingest/vertexai): scope read failures to what they cover by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21239
* fix(ui): use the STG environment value in the view builder by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21456
* feat(ingest/snowflake): recognise Snowflake tags written by DataHub by [@treff7es](https://github.com/treff7es) in https://github.com/datahub-project/datahub/pull/21119
* fix(data-products): validate parent data product when creating data products by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21307
* ci(smart-testing): compute Playwright smart selection in shadow mode by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21368
* build(react): upgrade antd version 4 to 5 by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21082
* feat(settings): hide Show Applications toggle behind SHOW_APPLICATIONS_FEATURE_TOGGLE by [@jjoyce0510](https://github.com/jjoyce0510) in https://github.com/datahub-project/datahub/pull/21432
* fix(graph): serve stale container snapshots while a partial rebuild runs by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21414
* refactor(ingest): move shared repository documents code into repository_documents by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21230
* feat(ingest/gitlab): add gitlab-documents source by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21225
* fix(ingest/qlik-sense): stop Qlik Cloud read gaps from failing the run by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21468
* feat: add Star us on Github asks by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21250
* fix(ingestion/qlik): make Qlik Cloud warnings actionable by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21469
* fix(lineage): return column-level lineage edges from the lineage scroll endpoint by [@brock-acryl](https://github.com/brock-acryl) in https://github.com/datahub-project/datahub/pull/21413
* fix(editor): show raster data images in read-only descriptions by [@benjiaming](https://github.com/benjiaming) in https://github.com/datahub-project/datahub/pull/21489
* fix(ingest/informatica): batch taskflow export and survive export timeouts by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21471
* feat(search): serve semantic search through the semantic template behind a switch by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21473
* fix(ingest/informatica): never soft-delete on partial reads or external datasets by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21472
* feat(search): route an entity URN on the semantic template to similarity by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21474
* docs(cloud): add v2.4.6 DataHub Cloud release notes by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21496
* fix(build): set the Java module version on clean tag builds by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21487
* docs: remove Data Contracts feature docs by [@jjoyce0510](https://github.com/jjoyce0510) in https://github.com/datahub-project/datahub/pull/21424
* fix(ingest/airflow): use the Teradata operator schema as the default database by [@DG47](https://github.com/DG47) in https://github.com/datahub-project/datahub/pull/20561
* docs(cloud): self-serve image registry access for the remote executor by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/21500
* fix(zdu): update the ZDU E2E framework for Search V3 entity indices by [@gdatahub](https://github.com/gdatahub) in https://github.com/datahub-project/datahub/pull/21497
* feat(ui): stop coloring view freshness clocks by age by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21021
* docs(automations): explain Snowflake description sync rules by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/20457
* feat(ingest/kafka-connect): support ByLogicalTableRouter and link Debezium column lineage to stored topic field paths by [@arunvasudevan](https://github.com/arunvasudevan) in https://github.com/datahub-project/datahub/pull/20898
* docs(ingest/informatica): describe stale metadata removal and external dataset stubs by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21499
* ci(release): remove hotfix branch workflows and scripts by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/21518
* chore(test): Update test weights from CI runs (2026-11-23) by [@github-actions](https://github.com/github-actions)[bot] in https://github.com/datahub-project/datahub/pull/21513
* docs: send integration events via dataLayer, remove hardcoded gtag by [@lakshay-nasa](https://github.com/lakshay-nasa) in https://github.com/datahub-project/datahub/pull/21264
* fix(ingest): JSON-safe run-summary recipe and redact header credentials by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21533
* test(playwright): save and remove upstream and downstream lineage from the graph by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21091
* test(playwright): cover the data product lifecycle by [@chriscollins3456](https://github.com/chriscollins3456) in https://github.com/datahub-project/datahub/pull/21090
* fix(ingestion): link api, ml and business attribute entities to their UI routes by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21220
* feat(dataproduct): allow creating data products without a domain by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21223
* fix(auth): make structured property and tag writes follow policies by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21453
* ci(ingest): let unit-test-only connectors skip the full integration suite by [@arniesaha](https://github.com/arniesaha) in https://github.com/datahub-project/datahub/pull/21377
* ci(ingest): faster, steadier PR feedback for metadata-ingestion by [@arniesaha](https://github.com/arniesaha) in https://github.com/datahub-project/datahub/pull/21376
* fix(ingest/profiling): label a profile from the bound the source applied by [@sgomezvillamor](https://github.com/sgomezvillamor) in https://github.com/datahub-project/datahub/pull/20269
* feat(ingest/csv-enricher): read CSV from S3 and other remote paths by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21531
* feat(ingest/csv-enricher): support structured properties on columns by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21530
* fix(ingest/grafana): skip General folder (folderId 0) container membership by [@mvanhorn](https://github.com/mvanhorn) in https://github.com/datahub-project/datahub/pull/18483
* test(e2e-playwright): fix flaky access token test and stop leaking month-long tokens by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21422
* feat(ui/policies): include subdomains in the policy domain picker by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21194
* docs(lineage): add feature guide for grouping lineage by lens by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21187
* feat(search): let a showInGlobalContext filter lift only the placement default by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21490
* fix(openapi): raise YAML limit for codegen and fail when no controllers generate by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21558
* test(ingest/ldap): pin osixia/openldap to 1.5.0 by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21560
* feat(mcp): add DataHub's built-in MCP server, off by default by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21332
* feat(search): search agent skill instructions and required tools via Search V3 other by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21423
* feat(search): type provider throttles and keyword search through a vector template by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21493
* fix(graphql): enforce entity type and fail closed on delete authorization by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21488
* feat(lineage): expose a hidden lineage-state marker for e2e tests by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21189
* feat(gms): add If-Entity-Exists header to skip writes to missing entities by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21420
* fix(graph): stop lineage walks at their hop deadline and report partial results by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21491
* feat(ingest/looker): emit explore hidden flag as a custom property by [@aviraj-gour](https://github.com/aviraj-gour) in https://github.com/datahub-project/datahub/pull/21475
* fix(executor): log the run output echo at INFO by [@rajatoss](https://github.com/rajatoss) in https://github.com/datahub-project/datahub/pull/21529
* feat(entity): delete references before entity on hard delete by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21481
* chore(i18n): backfill missing Spanish translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21541
* chore(i18n): backfill missing Brazilian Portuguese translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21542
* chore(i18n): backfill missing French translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21543
* chore(i18n): backfill missing Italian translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21544
* chore(i18n): backfill missing Norwegian Bokmål translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21545
* chore(i18n): backfill missing Swedish translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21546
* chore(i18n): backfill missing Hungarian translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21547
* chore(i18n): backfill missing Finnish translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21548
* chore(i18n): backfill missing Chinese (Taiwan) translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21551
* chore(i18n): backfill missing Russian translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21552
* fix(ui): preserve custom assertion categories in navigation by [@MSDehghan](https://github.com/MSDehghan) in https://github.com/datahub-project/datahub/pull/20176
* chore(i18n): backfill missing Japanese translations (69 keys) by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21549
* fix(ingestion/qlik): use the app's value for variables set in IF branches by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21522
* fix(ingestion/qlik): wait for a restarting on-prem Engine by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21523
* feat(ingestion/qlik): map on-prem QVDs of storage connections to their files by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21524
* fix(ingest/grafana): survive malformed dashboards, panels and pages by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21554
* fix(ingestion/qlik): link Qlik Cloud tables to the other apps' tables they load by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21525
* fix(ui): send GitHub star click surface to Mixpanel and track Resources menu clicks by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21484
* feat(ingestion/qlik): link QVDs Qlik Cloud apps store on external storage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21526
* docs(ingestion/qlik): restructure the Qlik Sense source docs by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21527
* feat(ingestion/qlik): link on-prem BINARY loads to the app or file they load by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21538
* ci(playwright): enable Gradle cache when fork path builds images with Gradle by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21584
* feat(ingest/qlik-sense): name files on connections of unknown storage by connection and path by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21553
* feat(ingest/qlik-sense): read scripts Qlik Cloud apps include by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21555
* feat(ingest/sigma): add Data Model join-key column lineage from /spec by [@kyungsoo-datahub](https://github.com/kyungsoo-datahub) in https://github.com/datahub-project/datahub/pull/20247
* feat(ingest/qlik-sense): name sources the API key can't list from the upstream lineage graph by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21557
* feat(ingest/qlik-sense): link lineage graph database tables through reload SQL by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21562
* feat(ingest/qlik-sense): give datasets named from the upstream graph their lib:// path by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21570
* fix(bigquery): decode JSON escape sequences in BigQuery object descriptions by [@pavlo-suprun-wpengine](https://github.com/pavlo-suprun-wpengine) in https://github.com/datahub-project/datahub/pull/19451
* fix(entity): skip graph references over the limit by default instead of refusing the delete by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21580
* docs(website): update CONTEXT 2026 banner to on-demand sessions by [@tylerjbarry](https://github.com/tylerjbarry) in https://github.com/datahub-project/datahub/pull/21595
* fix(search): OpenSearch 3.5 floor for vector template rungs and four more template gap fixes by [@alexjst](https://github.com/alexjst) in https://github.com/datahub-project/datahub/pull/21596
* fix(deps): bump shiro, postgresql, opentelemetry, kerby, json-smart, wcmatch for CVEs by [@supersingh05](https://github.com/supersingh05) in https://github.com/datahub-project/datahub/pull/21597
* ci(metadata-io): restore one warmed Gradle User Home instead of another job's by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21586
* fix(ingest/vertexai): never write to GCP, and skip only unreadable items by [@agarwal-shreyas](https://github.com/agarwal-shreyas) in https://github.com/datahub-project/datahub/pull/21480
* fix(search): keep non-user results in mixed searches that filter users by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21483
* fix(data-products): reject a Data Product parent that is one of its descendants on every API by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21485
* ci(release): require patch_version in Cut Tag and drop hotfix trigger from AI service by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/21599
* fix(ui): keep explicitly selected subdomains in the policy domain picker by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21578
* fix(ingest/athena): keep columns of tables with nested array types by [@am2222](https://github.com/am2222) in https://github.com/datahub-project/datahub/pull/21498
* fix(delete): detach role references when a role is hard-deleted by [@asikowitz](https://github.com/asikowitz) in https://github.com/datahub-project/datahub/pull/21232
* feat(ui): remove pinned links from settings -> homepage by [@purnimagarg1](https://github.com/purnimagarg1) in https://github.com/datahub-project/datahub/pull/21466
* fix(ingest/qlik-sense): count kept readers toward graph-named dataset paths by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/21593
* ci(smoke): run more pytest batches on pull requests by [@sachetansabhahit](https://github.com/sachetansabhahit) in https://github.com/datahub-project/datahub/pull/21534
* ci: resolve Maven Central artifacts through Google's mirror in CI by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21604
* test(smoke): wait for data product grants before createDataProduct and setDomain by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21605
* fix: return applications for Metric and SemanticModel in GraphQL and UI by [@v-tarasevich-blitz-brain](https://github.com/v-tarasevich-blitz-brain) in https://github.com/datahub-project/datahub/pull/21576
* fix(zdu): pull quickstart images instead of the retired head tag by [@gdatahub](https://github.com/gdatahub) in https://github.com/datahub-project/datahub/pull/21602
* fix(ingest/dbt): strip embedded URL credentials from redacted artifact paths by [@cclaude-datahub-project](https://github.com/cclaude-datahub-project)[bot] in https://github.com/datahub-project/datahub/pull/21585
* docs(cloud): add v2.4.7 DataHub Cloud release notes by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21611
* fix(sql-parsing): map INSERT column lists positionally in column lineage by [@acrylJonny](https://github.com/acrylJonny) in https://github.com/datahub-project/datahub/pull/20908
* build: apply Spotless and maven-publish only to Java projects by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21624
* docs: document hard delete graph reference env vars by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21621
* build(yarn): serialise the yarn installs in Gradle by [@devashish2203](https://github.com/devashish2203) in https://github.com/datahub-project/datahub/pull/21625
* fix(entity-graph-cache): defer sync invalidation until the write is searchable by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21626
* fix: stop forcing DEBUG in executor loggers; parse DATAHUB_DEBUG one way by [@rajatoss](https://github.com/rajatoss) in https://github.com/datahub-project/datahub/pull/21598
* ci(smart-testing): let a repo variable turn on Playwright smart selection by [@priyabratadas-dh](https://github.com/priyabratadas-dh) in https://github.com/datahub-project/datahub/pull/21635
* feat(ingest/snowflake): ingest interactive tables as datasets by [@alokr-dhub](https://github.com/alokr-dhub) in https://github.com/datahub-project/datahub/pull/21476
* perf(graphql): page glossary and domain child listings and check only the requested page by [@max-datahub](https://github.com/max-datahub) in https://github.com/datahub-project/datahub/pull/21617
* fix: cherry-pick security and search fixes to releases/v1.10.0 by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/21932
* feat(mcp): cherry-pick DataHub Core's MCP server work to releases/v1.10.0 by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/21990
* fix: cherry-pick search and UI fixes to releases/v1.10.0 by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/22022
* feat(mcp): turn DataHub's MCP server on by default (v1.10.0 cherry-pick) by [@nwadams](https://github.com/nwadams) in https://github.com/datahub-project/datahub/pull/22053
* fix(search): keep embeddings out of V2 base entity indices and default defer-matched-field-source off by [@david-leifker](https://github.com/david-leifker) in https://github.com/datahub-project/datahub/pull/22058
* fix(ingest/deps): raise sqlparse, pypdf, lxml and filelock floors for CVEs (v1.10.0 cherry-pick) by [@skrydal](https://github.com/skrydal) in https://github.com/datahub-project/datahub/pull/22056
* fix: cherry-pick search, document page and auth logging changes to releases/v1.10.0 by [@anshbansal](https://github.com/anshbansal) in https://github.com/datahub-project/datahub/pull/22116

### New Contributors
* [@DG47](https://github.com/DG47) made their first contribution in https://github.com/datahub-project/datahub/pull/20469
* [@frelyf](https://github.com/frelyf) made their first contribution in https://github.com/datahub-project/datahub/pull/19569
* [@tcconnally](https://github.com/tcconnally) made their first contribution in https://github.com/datahub-project/datahub/pull/18426
* [@toyeshhm](https://github.com/toyeshhm) made their first contribution in https://github.com/datahub-project/datahub/pull/19706
* [@ajanaku1](https://github.com/ajanaku1) made their first contribution in https://github.com/datahub-project/datahub/pull/19089
* [@Aaaaarin](https://github.com/Aaaaarin) made their first contribution in https://github.com/datahub-project/datahub/pull/19052
* [@willchen-pixel](https://github.com/willchen-pixel) made their first contribution in https://github.com/datahub-project/datahub/pull/20117
* [@CodewithJha](https://github.com/CodewithJha) made their first contribution in https://github.com/datahub-project/datahub/pull/21181
* [@ppiont](https://github.com/ppiont) made their first contribution in https://github.com/datahub-project/datahub/pull/15396
* [@sergeich](https://github.com/sergeich) made their first contribution in https://github.com/datahub-project/datahub/pull/20919
* [@michaelmartin99](https://github.com/michaelmartin99) made their first contribution in https://github.com/datahub-project/datahub/pull/18928
* [@MikeNitsenko](https://github.com/MikeNitsenko) made their first contribution in https://github.com/datahub-project/datahub/pull/20588
* [@mvanhorn](https://github.com/mvanhorn) made their first contribution in https://github.com/datahub-project/datahub/pull/18483
* [@pavlo-suprun-wpengine](https://github.com/pavlo-suprun-wpengine) made their first contribution in https://github.com/datahub-project/datahub/pull/19451
* [@am2222](https://github.com/am2222) made their first contribution in https://github.com/datahub-project/datahub/pull/21498

**Full Changelog**: https://github.com/datahub-project/datahub/compare/v1.9.1...v1.10.0

## [v1.9.1](https://github.com/datahub-project/datahub/releases/tag/v1.9.1) {#v1-9-1}

Released on 2026-11-19 by [@datahub-release-bot[bot]](https://github.com/apps/datahub-release-bot).

### v1.9.1

#### Release Availability Date

19 Nov 2026

#### Fixes

- **OpenSearch semantic search with multiple OR groups.** On OpenSearch 2.x, semantic search returned no results when its filter had two or more OR groups. Views built from "any of" rules send those filters, so semantic search scoped by such a view came back empty. The kNN filter now keeps OR groups at parent-document scope. Elasticsearch 8 is unchanged. ([[#21283](https://github.com/datahub-project/datahub/pull/21283)](https://github.com/datahub-project/datahub/pull/21283))
- **OpenJDK 25.0.5.1 in the service images.** The DataHub service images (GMS, frontend, MAE consumer, MCE consumer, upgrade, and actions) pick up OpenJDK 25.0.5.1 to address CVE-2026-114938. Cached Wolfi package layers no longer keep the previous JDK. ([[#21379](https://github.com/datahub-project/datahub/pull/21379)](https://github.com/datahub-project/datahub/pull/21379))

Both fixes are cherry-picked onto `hotfixes/v1.9.0` in [[#21393](https://github.com/datahub-project/datahub/pull/21393)](https://github.com/datahub-project/datahub/pull/21393).

**Full Changelog**: https://github.com/datahub-project/datahub/compare/v1.9.0...v1.9.1


## [v1.9.0](https://github.com/datahub-project/datahub/releases/tag/v1.9.0) {#v1-9-0}

Released on 2026-11-16 by [@datahub-release-bot[bot]](https://github.com/apps/datahub-release-bot).

### v1.9.0

#### Release Availability Date

16 Nov 2026

#### Requirements

- **CLI / Python SDK:** 1.7.0.19
- **Helm chart:** 1.1.10

Upgrade actions are in [Breaking Changes for v1.9.0](https://docs.datahub.com/docs/how/breaking-changes#v190).

#### Highlights

- **Metrics are on by default.** `METRICS_ENABLED` now defaults to `true`, which turns on the Metrics page, the `/metrics` route, and the backend wiring for Metric and Semantic Model. v1.8.0 defaulted to `false`. Set `METRICS_ENABLED=false` to turn it off.
- **Google Drive source (Alpha).** Ingests Google Docs from chosen folders and shared drives as Document entities, so they are searchable, including with semantic search.
- **`datahub recipe probe`.** Checks what a recipe would ingest before a run. `probe`, `test-connection`, and `validate` now use exit code 2 for bad input, 3 for a source failure, and 1 for DataHub, the connector, or a missing package.
- **Elasticsearch 7.x is no longer supported.** Use Elasticsearch 8.x, or OpenSearch 2.x or 3.x.
- **System client credentials go only to the configured server.** A client created without a token sends `DATAHUB_SYSTEM_CLIENT_ID` and `DATAHUB_SYSTEM_CLIENT_SECRET` only to the server in `DATAHUB_GMS_URL`. UI-managed ingestion refuses recipes that would send them elsewhere.

#### Product

- Child Applications appear in the parent Application's Assets tab. ([[#20420](https://github.com/datahub-project/datahub/pull/20420)](https://github.com/datahub-project/datahub/pull/20420))
- Group search ranks results by relevance instead of creation time. ([[#21073](https://github.com/datahub-project/datahub/pull/21073)](https://github.com/datahub-project/datahub/pull/21073))
- The schema filter menu and the default Navigate sidebar were fixed. ([[#21150](https://github.com/datahub-project/datahub/pull/21150)](https://github.com/datahub-project/datahub/pull/21150))
- A button label stays visible in Firefox after loading ends. ([[#21073](https://github.com/datahub-project/datahub/pull/21073)](https://github.com/datahub-project/datahub/pull/21073))

#### Platform

- Assertion status comes from the latest run across results. ([[#20954](https://github.com/datahub-project/datahub/pull/20954)](https://github.com/datahub-project/datahub/pull/20954))
- A race condition in reindexing is fixed. ([[#21073](https://github.com/datahub-project/datahub/pull/21073)](https://github.com/datahub-project/datahub/pull/21073))
- Concurrent sign-up or password reset no longer shares one hash digest across threads, so a corrupt password hash cannot be stored. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- Batch tag and glossary term writes keep every column's change, not just the last one. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- An aspect left unchanged by a write hook keeps its stored version and does not add a history row. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- `datahub-upgrade -u Cleanup` and `-u LoadIndices` start again. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- When the token store cannot be read, GMS returns **503** with `Retry-After` instead of **401**. The delay is set by `AUTH_UNAVAILABLE_RETRY_AFTER_SECONDS` (default 3) plus up to `AUTH_UNAVAILABLE_RETRY_AFTER_JITTER_PERCENT` (default 50) percent. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- With separate producer and consumer Kafka settings, the admin client uses the producer security protocol and applies the MSK IAM configuration. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))
- Sliced scroll reuses the point-in-time across pages, and cached search handlers are isolated by field metadata. ([[#21256](https://github.com/datahub-project/datahub/pull/21256)](https://github.com/datahub-project/datahub/pull/21256))

#### Ingestion

- The UI-managed ingestion executor validates `extra_pip_requirements` before it installs them. ([[#21203](https://github.com/datahub-project/datahub/pull/21203)](https://github.com/datahub-project/datahub/pull/21203))
- The ingestion framework runs on SQLAlchemy 2.0. `acryl-datahub` requires `click>=8.3.3` and `anyio>=4.14.2`.
- DataHub Lite uses SQLite for new instances. DuckDB is a separate extra.
- The `hive` and `presto` sources no longer use PyHive.

#### Security

- **Apache ZooKeeper 3.8.8.** Fixes CVE-2026-100252, CVE-2026-100300, CVE-2026-100302, CVE-2026-115448, and CVE-2026-100235. It is a patch release on the 3.8 line, so the API is unchanged. ([[#21258](https://github.com/datahub-project/datahub/pull/21258)](https://github.com/datahub-project/datahub/pull/21258))
- **Apache Thrift (libthrift) 0.24.0** for CVE-2026-48586. ([[#19932](https://github.com/datahub-project/datahub/pull/19932)](https://github.com/datahub-project/datahub/pull/19932))
- **lz4-java 1.11.4** for CVE-2026-106451. ([[#20298](https://github.com/datahub-project/datahub/pull/20298)](https://github.com/datahub-project/datahub/pull/20298))
- **Node.js 22.23.4.** ([[#20605](https://github.com/datahub-project/datahub/pull/20605)](https://github.com/datahub-project/datahub/pull/20605))
- **org.json 20260814** for CVE-2026-59171. ([[#21201](https://github.com/datahub-project/datahub/pull/21201)](https://github.com/datahub-project/datahub/pull/21201), via [[#21203](https://github.com/datahub-project/datahub/pull/21203)](https://github.com/datahub-project/datahub/pull/21203))
- **netty-tcnative 2.0.84** and **filelock 4.2.1**. ([[#21174](https://github.com/datahub-project/datahub/pull/21174)](https://github.com/datahub-project/datahub/pull/21174), via [[#21203](https://github.com/datahub-project/datahub/pull/21203)](https://github.com/datahub-project/datahub/pull/21203))
- **Bouncy Castle (jdk18on) 1.86.** ([[#19924](https://github.com/datahub-project/datahub/pull/19924)](https://github.com/datahub-project/datahub/pull/19924))
- **JLine 4.3.1.**
- **Python floors:** `deepdiff` and `click` ([[#19928](https://github.com/datahub-project/datahub/pull/19928)](https://github.com/datahub-project/datahub/pull/19928)), `anyio>=4.14.2` and `soupsieve>=2.9.0` ([[#19925](https://github.com/datahub-project/datahub/pull/19925)](https://github.com/datahub-project/datahub/pull/19925)), `pyasn1` 0.6.5 ([[#20845](https://github.com/datahub-project/datahub/pull/20845)](https://github.com/datahub-project/datahub/pull/20845)), and `setuptools` 84.1.0.
- **Java dependencies:** netty, Vert.x, reactor-netty, Guava, snappy-java, and protobuf were bumped. ([[#20954](https://github.com/datahub-project/datahub/pull/20954)](https://github.com/datahub-project/datahub/pull/20954))
- **Hazelcast** deserializes only allow-listed classes from its peers. See Breaking Changes.
- **DataHub Documents** no longer parses Markdown link and image syntax, which closes a denial-of-service path in Python-Markdown (CVE-2019-25781). See Breaking Changes.

#### Deprecations

- Audit stamps that only repeat the DataHub write are deprecated in favor of `systemMetadata.aspectCreated` and `systemMetadata.aspectModified`. The old fields remain and are still indexed.
- `GET /admin` and `GET /health` on the Play port (9002) are deprecated as health checks. They still return `200 GOOD`, or `503` during graceful shutdown.

#### Breaking Changes

The full list, with actions, is in [Breaking Changes for v1.9.0](https://docs.datahub.com/docs/how/breaking-changes#v190). The main changes are:

- **Authorization.** Changing an entity's platform instance or domain is checked against both the old and the new value. Assertion APIs apply the same asset-level permissions as the UI. Scheduling an ingestion source requires permission. Invite tokens that assign a role require **Manage User Credentials** and **Manage Policies**. Privilege-constraint denials on tags and structured properties return **403** instead of **400**.
- **Search.** Elasticsearch 7.x is removed. Search V3 keyword scoring, default query fields, indexed fields, and the lineage and browse templates changed. Timeseries indices refresh every 60 seconds by default.
- **Hard rollback.** The UI Rollback button and `datahub ingest rollback --nuke` no longer delete an entity once another run or a user has written to it.
- **Conditional writes.** `If-Version-Match` and `If-Modified-Since` apply to generic JSON patches.
- **Ingestion.** Airflow plugin datasets use the same URNs as the S3, GCS, and Azure Blob sources, so lineage recorded under old URNs stays on the old datasets. dbt `manifest_path` treats `*`, `?`, `[`, and `]` as glob characters, and semantic models are no longer modeled as warehouse tables. Sigma runs fail when an entity listing fails. The profiling config classes lost their `GE` prefix.
- **CLI.** `datahub recipe` commands return the exit codes above. The `cloud` pip extra was removed from `acryl-datahub`.
- **Logging and startup.** GMS no longer writes DEBUG logs to `gms.debug.log` by default. GMS, MAE, and MCE no longer wait on the `DataHubUpgradeHistory_v1` marker.

**Full Changelog**: https://github.com/datahub-project/datahub/compare/v1.8.0...v1.9.0


## [v1.6.0.5](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.5) {#v1-6-0-5}

Released on 2026-11-12 by [@supersingh05](https://github.com/supersingh05).

### DataHub v1.6.0.5

Patch release for the **v1.6.0 LTS** line. Focus is security: November CVE dependency bumps, Jackson 2.22.4, and hardening of the `datahub-documents` source, which now also works without outbound network access.

**Full diff:** https://github.com/datahub-project/datahub/compare/v1.6.0.4...v1.6.0.5

---

#### Operator notes

- **`datahub-documents` no longer parses Markdown links or images, and partitioning has a CPU-time limit.** Link and image syntax is kept as literal text, which removes the quadratic parsing path behind CVE-2019-25781. Partitioning one document stops after `partition_timeout_seconds` (default 30 s) ([#21204](https://github.com/datahub-project/datahub/pull/21204), from [#21125](https://github.com/datahub-project/datahub/pull/21125)).
  - A document that hits the limit is skipped with a warning and counted in `num_documents_partition_timeout`. Its hash is still recorded, so it is not retried until its content changes. Embeddings written by an earlier version are left in place.
- **The spaCy model `en_core_web_sm` is now bundled in the images.** `unstructured` loads this model the first time it partitions text. Earlier v1.6.0 images did not include it, so `datahub-documents` (and other `unstructured`-based sources) downloaded it from github.com on first use. Without outbound access, each document failed after a 120 s timeout with `Failed to download spaCy model`, and the run still reported success with 0 chunks. The model is now installed in the bundled ingestion venvs of the `datahub-actions` images and in the full `datahub-ingestion` image ([#21210](https://github.com/datahub-project/datahub/pull/21210), from [#19554](https://github.com/datahub-project/datahub/pull/19554)).
  - **Documents that failed this way on v1.6.0.4 or earlier are not re-processed automatically.** Their hashes were recorded, so they are skipped as unchanged until their content changes. Edit those documents, or reset the source's state, to have them chunked.
  - Loading the model raises the memory used by `datahub-documents` runs. The Helm chart's default `acryl-datahub-actions` memory limit (512Mi) leaves little headroom, so consider raising it if you use Documents, especially if runs can overlap.
- **Fresh installs of `acryl-datahub` work again.** `sqlglot[c]` is pinned to **30.11.0**. PyPI no longer serves `sqlglotc` wheels for 30.7.0–30.10.0, so with the previous 30.8.0 pin every fresh install of this line tried to build `sqlglotc` from source and failed ([#21204](https://github.com/datahub-project/datahub/pull/21204)).

---

#### Security

| Area | Fix |
| --- | --- |
| Jackson | **2.22.4**: jackson-dataformat-smile CVE-2026-104895 (GHSA-h3c2-2m49-r49w, unbounded allocation in the async parser) and jackson-dataformat-cbor CVE-2026-106554 (GHSA-cjg7-h3pr-p927) ([#21208](https://github.com/datahub-project/datahub/pull/21208)) |
| Java runtime libraries | org.json **20260814** (CVE-2026-59171), netty-tcnative **2.0.84.Final** (CVE-2026-116541), json-smart / accessors-smart **2.6.1** (CVE-2026-113602) ([#21204](https://github.com/datahub-project/datahub/pull/21204)) |
| unstructured / filelock | unstructured **0.27.37** lifts the `filelock&lt;4` cap; filelock **4.2.10** (CVE-2026-112940); snowflake-connector-python resolves to 4.8.1 ([#21204](https://github.com/datahub-project/datahub/pull/21204)) |
| Other Python | pyasn1 **≥0.6.5** (CVE-2026-119194 / 119195 / 119196 / 119197), markdown **≥3.11.3** ([#21204](https://github.com/datahub-project/datahub/pull/21204)) |

**markdown 3.11.3 does not fix CVE-2019-25781 by itself.** Advisories list 3.0–3.11.2 as affected, so the floor clears scanners, but 3.11.3 still parses unclosed brackets in quadratic time. The `datahub-documents` change in the operator notes is the actual fix.

**Not included:**
- Jackson 2.21.2 / 3.1.2 and org.json 20250107 shaded inside `hazelcast-5.7.0.jar`. 5.7.0 is the latest Hazelcast OSS release.
- Guava CVE-2026-102554 in the copies shaded into graphql-java and Iceberg. The standalone guava is 33.7.2. Since v1.6.0.4, the embedded Hazelcast rejects Guava classes during deserialization.
- json-smart 1.3.2 and older Hadoop / Hive jars in the `datahub-actions` full image. They come from the bundled PySpark venv; the slim and locked images do not include it.

---

**Full Changelog:** https://github.com/datahub-project/datahub/compare/v1.6.0.4...v1.6.0.5


## [v1.6.0.4](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.4) {#v1-6-0-4}

Released on 2026-10-29 by [@supersingh05](https://github.com/supersingh05).

### DataHub v1.6.0.4

Patch release for the **v1.6.0 LTS** line. Focus is security: October CVE dependency bumps, an allow-list for Java deserialization in GMS's embedded Hazelcast, and tighter handling of system client credentials in the Python client.

**Full diff:** https://github.com/datahub-project/datahub/compare/v1.6.0.3...v1.6.0.4

---

#### Operator notes

- **Embedded Hazelcast only deserializes allow-listed classes from its peers.** Allowed: JDK types, `com.hazelcast.*`, `com.linkedin.metadata.*` and `org.javatuples.*` (search cache keys). Guava classes, including the copies bundled in graphql-java and Iceberg, are always rejected. Before, any process that could reach the cluster port (5701 by default) could trigger `readObject` on any `Serializable` class on the GMS classpath ([#20783](https://github.com/datahub-project/datahub/pull/20783), from [#20776](https://github.com/datahub-project/datahub/pull/20776)).
  - **No action needed for a standard deployment.** During a rolling upgrade from an older version, an upgraded GMS may not be able to read search cache keys that older pods wrote. Eviction skips those keys with a warning, and they expire with the cache TTL (`CACHE_TTL_SECONDS`, 10 minutes by default).
  - If an extension stores its own `Serializable` types in Hazelcast, allow them with `SEARCH_SERVICE_HAZELCAST_SERIALIZATION_ALLOWED_CLASSES` or `SEARCH_SERVICE_HAZELCAST_SERIALIZATION_ALLOWED_PACKAGE_PREFIXES` (comma-separated), or register a `HazelcastSerializationAllowListContributor` bean. Rejected types fail with `HazelcastSerializationException` ("Resolving class ... is not allowed").
- **Breaking (Python client): system client credentials are only sent to the configured GMS.** A client created without a token (REST emitter, `DataHubGraph`, `datahub-rest` sink) now attaches `DATAHUB_SYSTEM_CLIENT_ID` / `DATAHUB_SYSTEM_CLIENT_SECRET` only when its server matches `DATAHUB_GMS_URL` (or `DATAHUB_GMS_HOST` / `DATAHUB_GMS_PORT` / `DATAHUB_GMS_PROTOCOL`). Otherwise it connects without credentials and logs a warning. Hosts are compared as written, so `http://localhost:8080` and `http://127.0.0.1:8080` do not match ([#20783](https://github.com/datahub-project/datahub/pull/20783), from [#20717](https://github.com/datahub-project/datahub/pull/20717)).
- **Breaking (Python SDK): the `cloud` pip extra is removed.** `pip install 'acryl-datahub[cloud]'` no longer installs the cloud package; pip only warns about the missing extra. Install `acryl-datahub-cloud` directly; it pins the matching `acryl-datahub` ([#20676](https://github.com/datahub-project/datahub/pull/20676), from [#20325](https://github.com/datahub-project/datahub/pull/20325)).
- **Default managed-ingestion CLI version is now 1.7.0.17**, so UI-triggered ingestion installs a CLI that includes the dependency fixes below ([#20676](https://github.com/datahub-project/datahub/pull/20676)).

---

#### Security

| Area | Fix |
| --- | --- |
| Frontend SSO | pac4j **6.5.8**, play-pac4j **13.0.3** (CVE-2026-82461 / 82462 / 82463 / 82464 / 82465); brings nimbus-jose-jwt 10.9.1, oauth2-oidc-sdk 11.38.2, json-smart 2.6.0 |
| Java runtime libraries | netty **4.2.19**, vert.x **4.5.35**, reactor-netty **1.3.8**, guava **33.7.2**, snappy-java **1.1.10.12**, protobuf **4.36.2**, hadoop **3.4.2** (brings avro 1.11.4), google-api-client **2.9.2**, lz4-java **1.11.4** (CVE-2026-106451) |
| starlette / fastapi | starlette **≥1.3.1** (CVE-2026-48710 / 48817 / 48818 / 54282 / 54283), fastapi **≥0.133** |
| aiohttp and friends | aiohttp **≥3.14.4** (CVE-2026-111064), multidict **≥6.9.1** (CVE-2026-104874), mako **≥1.4.2** (CVE-2026-102991), fsspec **≥2026.6.0** (CVE-2026-104851) |
| Auth libraries | authlib **≥1.9.0** (CVE-2026-96760), joserfc **≥1.7.4** (CVE-2026-102946), PyJWT **≥2.15.0** |
| pip / certifi / setuptools | pip **≥26.2.2** and certifi **≥2026.10.19** (GHSA-6q48-6c7w-9gw2), setuptools **≥84.1.0** (GHSA-xmj3-9gf7-h52w) |
| Other Python | pypdf **≥6.19.0** (CVE-2026-103000), snowflake-sqlalchemy **≥1.11.0** (CVE-2026-15736), opentelemetry-api **≥1.45.1** (CVE-2026-114603), urllib3 **≥2.8.0** |
| Node.js | **22.23.4** (October 2026 security release) |
| Images | CA trust store refresh and Python floors in the Docker ingestion constraints |

**Not included:** oauthlib 4.0.0 (CVE-2026-49264 / 49265). This line uses databricks-sql-connector 2.9.6, which caps oauthlib below 4; oauthlib stays at 3.3.1.

---

#### Fixes and CI

- The backported `semanticText` document tests now match the v1.6.0 source, so `ci (3.11/3.12, testQuick)` passes on this branch again ([#20676](https://github.com/datahub-project/datahub/pull/20676)).
- pytest capped below 10 in the Airflow and Prefect plugin setups; Grafana and Prometheus images pinned in the Grafana integration test ([#20783](https://github.com/datahub-project/datahub/pull/20783)).

---

**Full Changelog:** https://github.com/datahub-project/datahub/compare/v1.6.0.3...v1.6.0.4


## [v1.8.0](https://github.com/datahub-project/datahub/releases/tag/v1.8.0) {#v1-8-0}

Released on 2026-10-12 by [@datahub-release-bot[bot]](https://github.com/apps/datahub-release-bot).

### v1.8.0

#### Release Availability Date

22 Oct 2026

#### Requirements

- **CLI / Python SDK:** 1.7.0.14
- **Helm chart:** 1.1.8

Upgrade actions are in [Updating DataHub](https://docs.datahub.com/docs/how/updating-datahub#v180).

#### Highlights

- **OpenSearch 3.x.** Supported next to OpenSearch 2.x and Elasticsearch 8.x. The engine version is detected automatically. OpenSearch 3.x will not create new indexes with the `nmslib` kNN engine, and it enforces the 512-byte document-id limit on bulk writes.
- **Metrics and Semantic Models.** Charts, dashboards, and datasets can take a Metric as an upstream, with column-level lineage through metric upstreams. Metrics and Semantic Models are included in global search. The feature ships **off**. Set `METRICS_ENABLED=true` on GMS to show it.
- **Dark mode.** A dark theme is in this release and stays **off** until `THEME_DARK_MODE_ENABLED=true`. With that set, the toggle is under **Settings → Appearance**.
- **Structured Properties.** Creating, editing, and viewing a structured property is a page rather than a side drawer. Allowed values can be reordered, each with an optional description. Leaving the page with unsaved edits prompts before discarding them. The properties table adds **Type** and **Platforms** columns.
- **Data Products.** Data Products can nest under a parent Data Product. Data Products are filterable in global search. On upgrade, a one-time system update fills the asset-side `dataProducts` search field from stored membership so that filter matches existing members. It is on by default (`BOOTSTRAP_SYSTEM_UPDATE_DATA_PRODUCT_ASSETS_ENABLED=true`).
- **New ingestion sources.** [IBM/HCL Informix](https://docs.datahub.com/docs/generated/ingestion/sources/informix), [Monte Carlo](https://docs.datahub.com/docs/generated/ingestion/sources/montecarlo), and SQLMesh.

#### Product

- **Compliance forms** can be assigned to owners of a specific ownership type.
- **Deprecation date** input is editable.
- **Languages in public beta:** Japanese, Simplified Chinese, Traditional Chinese, and Russian.
- **Sidebars.** Domains, glossary, metrics, and documents sidebars can sort and filter. The home page Domains module lists up to 25 domains.
- **Views** can filter on structured properties.
- **Incidents** can be raised on ML models, ML features, ML feature tables, and schema fields.

#### Platform

- **Search document ids (Search V3).** Search V3 documents use a SHA-256 of the entity URN as `_id`. V2 indexes are unchanged. If an environment already wrote V3 documents under URL-encoded ids, hashed ids are not an in-place rewrite. Run RestoreIndices with `-a clean`, or reindex into a fresh index. A fill without clean leaves the old `_id` in place and the next update creates a duplicate.
- **GraphQL worker pool.** When `GRAPHQL_CONCURRENCY_SEPARATE_THREAD_POOL=true`, pool sizes no longer follow the node’s CPU count. Defaults are the 8-core sizes: core 40, max 800. The separate pool stays off by default.
- **AWS IRSA.** GMS keeps one process-wide default credentials provider, built once and closed on shutdown.
- **Timeseries reads.** Dataset profile, usage, and operations, and dashboard usage statistics, require the matching View privileges on Rest.li and OpenAPI as well as GraphQL.
- **Access tokens.** Creating a token with no expiry is disabled. Allowed durations default to 1 hour, 1 day, 7 days, 30 days, 90 days, 180 days, and 365 days. Tokens that already exist, including never-expiring ones, keep working.
- **Query SQL.** Reading a query, a view definition, or `topSqlQueries` requires **View Entity Queries** on a subject dataset, or the platform privilege **View All Queries**. On upgrade, policies that already grant View Entity Page are backfilled with both. A policy created after the upgrade that only grants View Entity Page does not reveal query SQL.

#### Ingestion

**New sources:** IBM/HCL Informix, Monte Carlo, SQLMesh.

**Connectors:**

- **Snowflake.** Logical tables in semantic views keep their stored casing. `preserve_column_case` keeps Snowflake’s column casing in field paths and column-level lineage. It is off by default. Turning it on changes every column’s `schemaField` URN.
- **BigQuery.** Sharing linked datasets, multi-column partition info, and dataset profiles for materialized views. The profiler lives in its own package.
- **Cube.** Cube views are ingested as Semantic Models. `emit_semantic_model_entities: true` emits first-class semantic model, metric, and semantic-model dataset entities. That path needs `METRICS_ENABLED=true`.
- **Dataplex.** Metadata Export API extraction.
- **Metabase.** Column-level lineage, model ingestion, and collection tags and containers.
- **MicroStrategy.** Project schema can be ingested as a Semantic Model.
- **Power BI.** Lineage for BigQuery `EXTERNAL_QUERY`.
- **SAP Analytics Cloud.** Column-level lineage to SAP Datasphere for DWC live models, and SAC to SAP Datasphere live-model lineage.
- **SAP Datasphere.** Calculated column formulas are written into the column description.
- **Sigma.** Dataset lineage is recovered from Sigma’s connection metadata. See Breaking Changes.
- **Kafka Connect.** SQL Server is a three-level platform. See Breaking Changes.
- **Looker.** Per-field explore usage from System Activity.
- **Airbyte.** Inactive connections can be ingested by opting in. Doris can ingest Iceberg tables in non-default catalogs.

**Ingestion infrastructure:**

- Connector support tiers are **Alpha**, **Beta**, and **GA**. The old names Certified, Incubating, and Testing are removed.
- SQL lineage timeout is configurable.
- Structured property settings can be ingested from the Python SDK.
- Stdin envelope secrets are registered for masking when they arrive.
- `confluent-kafka` is 2.15.1. A custom `oauth_cb` must return an absolute expiry time, not a lifetime in seconds.

#### Breaking Changes

Full actions are in [Updating DataHub](https://docs.datahub.com/docs/how/updating-datahub#v180).

- **Sigma ingestion.** Sigma Dataset lineage URNs are built from `connection_to_platform_map` rather than `chart_sources_platform_mapping`. Add the Sigma `connectionId` to that map with the `env` and `platform_instance` your warehouse connector used. Set `convert_urns_to_lowercase: true` if you want the previous spelling for those table names.
- **Structured property hard-delete.** An active structured property cannot be hard-deleted, and its `propertyDefinition` aspect cannot be deleted directly, until the property is soft-deleted. The UI does both steps. Automation that issued one hard delete must soft-delete, then hard-delete.
- **Timeseries read authorization.** API clients that read dataset profile, usage, or operations with only entity GET need **View Dataset Profile**, **View Dataset Usage**, or **View Dataset Operations**. Dedicated timeseries APIs also require **Get Timeseries Aspect API** when REST API authorization is enabled.
- **Role and group membership.** Adding a role (`roleMembership`) requires **Manage Policies**. Adding a group member requires **Edit Group Members**. Adding a group owner requires **Edit Owners**. When the acting user is the one being added, both require **Manage Users & Groups**. **Edit Entity** on a user is no longer enough to grant that user Admin.
- **Analytics API.** `POST /openapi/v2/analytics/datahub_usage_events/_search` requires **Analytics API access** or **Manage System Operations**. The in-app analytics dashboard still uses **View Analytics**.
- **Compliance form assignment.** `batchAssignForm`, `batchRemoveForm`, `createDynamicFormAssignment`, and writes that change which forms are on an asset, require **Manage Compliance Forms**. Completing an assigned form is unchanged.
- **Asset summary settings.** `updateAssetSettings` and writes to `assetSettings` require **Edit Entity** or **Manage Asset Summary** on the asset. OpenAPI and Rest.li still treat the write as a generic entity update, so **Manage Asset Summary** alone is not enough there.
- **Never-expiring access tokens.** Disabled unless `ACCESS_TOKEN_ALLOW_NO_EXPIRY=true`. Set `ACCESS_TOKEN_ALLOWED_DURATIONS` to change the allowed TTLs.
- **OpenAPI create is per URN.** A principal with only **Create Entity** cannot overwrite an existing entity through create or UPSERT. Grant **Edit Entity** to callers that update existing entities.
- **Domain-scoped create.** Domain-scoped Create and Edit policies are evaluated against the domains proposed on a new entity. A `domains` PATCH requires **Edit Entity**, and domain-scoped Edit must allow both the previous and the new domain membership.
- **Group member removal.** `removeGroupMembers` removes members who only have the legacy `groupMembership` aspect.
- **Documents.** The default Editor role no longer has **Manage Documents**. Editors can create, edit, and move documents, and can delete documents they own.
- **Password hashes.** Reading `corpUserCredentials` requires **Manage User Credentials**.
- **Kafka Connect.** SQL Server sink URNs gain a `dbo` schema when `schema.name` is unset (`database.table` becomes `database.dbo.table`). A SQL Server source dataset with no resolvable schema is dropped with a warning. Oracle JDBC sinks emit `schema.table`.
- **Elasticsearch ingestion.** `acryl-datahub[elasticsearch]` requires `opensearch-py` 3.x. The 3.x client still talks to OpenSearch 2 clusters.
- **Great Expectations SQL profiler.** Removed. The SQLAlchemy profiler is the only SQL profiler. `profiling.method` and the `acryl-datahub[profiling-ge]` extra are gone. This does not affect the Great Expectations integration that ingests GX validation results.
- **MySQL, MariaDB, Doris, and TiDB profiling limits.** `profiling.profile_table_row_limit` and `profiling.profile_table_size_limit` are enforced. They were previously accepted and ignored. Both still default to unset on these sources.
- **`sql-queries`.** A run where every input line is unparseable, or every query fails, exits non-zero. `enable_lazy_schema_loading` is removed. Report fields `num_queries_processed_sequential` and `num_temp_tables_detected` are renamed.
- **Python SDK circuit breakers.** `Assertion` and `Operation` clients take `graph=` instead of `transport=`. GraphQL errors raise `GraphError`.
- **Connector support status names.** `SupportStatus.CERTIFIED`, `INCUBATING`, and `TESTING` are removed. Use `GA`, `BETA`, and `ALPHA`.
- **Python extras.** `notion`, `confluence`, `unstructured`, and `datahub-documents` require Python 3.11+ and are no longer installed by `acryl-datahub[all]`.
- **Kafka OAuth callbacks.** Since `confluent-kafka` 2.13, the second value returned by `oauth_cb` is an absolute expiry in epoch seconds. A callback that returns a lifetime such as `3600` now looks already expired.
- **Search indexing startup.** GMS refuses to start when it consumes MCLs and both UI indexing paths are off (`PRE_PROCESS_HOOKS_UI_ENABLED=false` and `PRE_PROCESS_HOOKS_REPROCESS_ENABLED` unset or false).
- **pgQueue idle sleep.** `DATAHUB_PGQUEUE_EMPTY_POLL_SLEEP_MS` and `DATAHUB_PGQUEUE_MCL_EMPTY_POLL_SLEEP_MS` are removed. Use the new min and per-topic max settings. pgQueue maintenance intervals must divide the clock (for example 15 minutes, not 7).
- **OpenAPI token recipes.** `get_token` is a typed object and cannot be combined with `token` or `bearer_token`.
- **Actions Kafka.** A pipeline whose Kafka source cannot connect stops, and the actions process exits, instead of staying up while consuming nothing.
- **Log line format.** `datahub-frontend`, `datahub-upgrade`, and GMS log lines no longer include the source line number.

#### Deprecations

- **OpenAPI v2 entity and relationship APIs** (`/openapi/v2/entity`, `/openapi/v2/relationship`) are deprecated in favor of `/openapi/v3/entity` and `/openapi/v3/relationship`. Timeseries, platform entity ingest, and timeline under v2 are not deprecated by this.
- **`semanticModelInfo.datasets`.** Membership is stored on the member. Datasets use `semanticModelProperties.semanticModel`. Metrics use `metricInfo.semanticModel`. Re-ingest Semantic Models after upgrade so metric-to-dataset lineage is populated. It is missing between the upgrade and that ingest.

#### Security

- Spring Framework 7.0.9, Spring Boot 4.0.8, Spring Security 7.0.7.
- Apache Parquet 1.18.1 (CVE-2026-73334).
- Apache Log4j 2.25.5 (CVE-2026-49844).
- Logback 1.5.38 (CVE-2026-9828, CVE-2026-10532).
- Apache Thrift `libthrift` 0.24.0 (CVE-2026-48586).
- pac4j 6.5.8 and play-pac4j 13.0.3 (CVE-2026-82461 through CVE-2026-82465).
- `acryl-datahub` no longer caps `setuptools`, so it installs alongside `setuptools>=83` (CVE-2026-59890).

#### Known Issues

None recorded in the v1.8.0 upgrade notes.


## [v1.6.0.3](https://github.com/datahub-project/datahub/releases/tag/v1.6.0.3) {#v1-6-0-3}

Released on 2026-09-25 by [@david-leifker](https://github.com/david-leifker).

### DataHub v1.6.0.3

Patch release for the **v1.6.0 LTS** line. Focus is security and authorization hardening, plus a few ingestion and platform fixes.

**Full diff:** https://github.com/datahub-project/datahub/compare/v1.6.0.2...v1.6.0.3

---

#### Operator notes

- **Python 3.11 is required** on this hotfix line (ingestion CLI/images and related packages). Python 3.10 is no longer supported for v1.6.0.x ([#19703](https://github.com/datahub-project/datahub/pull/19703)).
- **SecretService caller guard** defaults to `ENFORCE`. Secret encrypt/decrypt now requires an `OperationContext`; misconfigured callers fail closed instead of silently succeeding ([#17995](https://github.com/datahub-project/datahub/pull/17995)).
- **Opt-in frontend security headers.** Set `DATAHUB_SECURITY_HEADERS_FRAME_OPTIONS`, `DATAHUB_SECURITY_HEADERS_CONTENT_TYPE_OPTIONS`, and/or `DATAHUB_SECURITY_HEADERS_REFERRER_POLICY` to emit `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy`. Unset vars omit those headers ([#19848](https://github.com/datahub-project/datahub/pull/19848)).

---

#### Security

Dependency floors and library bumps, including:

| Area | Fix |
| --- | --- |
| Snowflake connector | Floor raised to **4.7.3** (CVE-2026-15925, plus 4.7.1/4.7.2 TLS SAN regression for account locators with `_`) |
| aiohttp | **3.14.3** (CVE-2026-69244 / 59881 / 69243) |
| pip | **26.2+** (CVE-2026-13346) |
| click | **≥8.3.3** (CVE-2026-7246) |
| deepdiff | **≥8.6.2** (CVE-2026-33155) |
| unstructured | **0.24.1** (CVE-2026-71428) |
| libthrift | **0.24.0** (CVE-2026-48586) |
| MariaDB Connector/J | **2.7.14+** (CVE-2026-55856/557/558) |
| Bouncy Castle | **1.86** |
| Wolfi actions image | `WOLFI_PKG_REFRESH` bump (CVE-2026-85091 / zlib) |
| Java stack | Spring Framework **7.0.9**, Boot **4.0.8**, Security **7.0.7**; Jackson **2.22.x**; Parquet **1.18.1**; JJWT **0.13.0**; httpclient5, OTel, GitPython, cryptography / pyOpenSSL, anyio, soupsieve |

Also: setuptools **≥83** is allowed so consumers can take CVE-2026-59890 ([#19601](https://github.com/datahub-project/datahub/pull/19601)).

---

#### Authorization and secrets

- `patchEntity` / `patchEntities` authorize against the **URN’s entity type**, not the client-supplied `entityType` argument ([#19872](https://github.com/datahub-project/datahub/pull/19872)).
- **Manage User Credentials** is required to write `corpUserCredentials` (GraphQL, OpenAPI, Rest.li) ([#19967](https://github.com/datahub-project/datahub/pull/19967)).
- Asset settings, compliance form assignment, and raw analytics search require the intended privileges ([#19750](https://github.com/datahub-project/datahub/pull/19750)).
- `getSecretValues` no longer fails the whole batch when one secret cannot be decrypted ([#19539](https://github.com/datahub-project/datahub/pull/19539)).

---

#### Features

- **`semanticText` aspect** — optional curated text used as the embedding source for semantic search, instead of the entity’s full body ([#18654](https://github.com/datahub-project/datahub/pull/18654)).

---

#### Ingestion

- **confluent-kafka** raised to **2.15.1**.
- urllib3 2.x (needed by unstructured 0.24.1); vcrpy **≥8.2.0** for aiohttp 3.14 compatibility.

---

**Full Changelog:** https://github.com/datahub-project/datahub/compare/v1.6.0.2...v1.6.0.3

