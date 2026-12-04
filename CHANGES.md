# Changes

Add mandatory steps (with `bts_mandatory_step`) that ignore filter.

Add downloads helper ("BTS_RESERVER").
When set, downloads try reserver URL first.
If not available, download uses original URL and makes a backup to reserver.  

## 2026 December 1

Auto-determine top dir after extracting from archive (if no hints provided).

Add steps filtering via setting BTS_STEP_FILTER_REGEX to [extended] regular expression.

## 2025 August 7
Added decorative changes, such as inclusion of recipe total step count
to the diagnostics next to id of the current step etc.

Certain developer enhancements added.

## 2024 November 19
A bunch of changes:
* Name of file indicating success of `bts_step` changed to
  lowercased dependency name with ".bts" prefix. E.g.: `.bts.mold`
* Downloaded files and build directories removed
  upon successful completion of step and entire job.
* Each `bts_get` invocation downloads and extracts to separate directory,
  named after BTS_STEP_TAG and downloaded file.
* BTS_BUILD_DIR sets common prefix to build directories.  
  By default build directory created next to source directory 
  with same name but ".build" suffix.
* BTS_WORK_DIR enables customization of `bts` working directory.  
  By default it is ".bts" in target directory. 
## 2024 August 20
* ___Job name___ derived from recipe pathname.
* Log file name changed from `bts.log` to `bts-{job name}.log`.