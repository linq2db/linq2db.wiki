NOTE: This document will be updated with more details after each new new feature/fix added to v3.


Also check corresponding [milestone](https://github.com/linq2db/linq2db/milestone/11) and [roadmap](https://github.com/linq2db/linq2db/issues/1764).

#### MERGE support
Pre-3.0 Merge API was introduced in linq2db 1.9.0 as a replacement for older API to provide full access to MERGE statement generation for all databases (which have support for MERGE statements) instead of older API, which had limited MERGE statement support with focus on SQL Server syntax. While it succeeded, it had major design issue - it was implemented as separate non-linq API with hidden dependencies on linq2db internals. As result it was impossible to use it with remote contexts and it started to interfere with improvements to main linq2db codebase.

This release resolves all those issues by integrating Merge API into existing linq-based infrastructure while preserving public API (so you don't need to change your code that calls Merge API methods). This allowed us:
- generate better SQL for MERGE in some cases (especially for MERGE SOURCE clauses)
- use MERGE over remote contexts

Also we finally removing pre-1.9.0 legacy Merge API, which wasn't receiving much fixes for a long time. If you still have code, that use it - it is time to migrate from it. This [article](https://linq2db.github.io/articles/sql/merge/Merge-API-Migration.html) provides all information you need to convert your calls to new API.


#### Various changes to API surface
- fixed typo in `MappingSchema` and `MappingSchemaInfo` classes method `GetEntites` name -> `GetEntities` ([#1275](https://github.com/linq2db/linq2db/issues/1275))
