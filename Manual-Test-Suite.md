
### Poster Sync
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-001|Sync inventory from Poster|Poster credentials are configured|Inventory data is updated successfully|
|TC-002|Poster product not mapped|Poster ID not in local config|Item is skipped or flagged|
|TC-003|Poster API rate limit|Poster rate limit exceeded|Retry or error is logged|
|TC-004|Poster token expired|API returns 401|Refresh or error reported|
|TC-005|Empty Poster response|Poster returns empty array|No changes or warning logged|
|TC-006|Partial sync from Poster|Poster sync returns 50%|Only received data is processed|
|TC-007|Poster sync with no changes|Poster and local stock match|No update needed|
|TC-008|Poster item ID with whitespace|ID has trailing spaces|Trimmed or error handled|
|TC-009|Poster API timeout|No response within 10s|Retry logic or timeout error|
|TC-010|Sync with missing stock ID|Stock config incomplete|Sync skips or logs issue|

### Statistics & Sales
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-011|Generate sales statistics|Sales data is available|Statistics are returned without error|
|TC-012|Empty stats data|No sales data for period|Returns empty statistics|
|TC-013|Large sales dataset|Stats include 10,000 entries|Results computed correctly|
|TC-014|Non-numeric sales value|Sales contain string|Function handles or logs error|
|TC-015|Stat merge across months|Merge from Jan to Feb|Totals remain correct|
|TC-016|Timezone mismatch|Poster returns UTC|Stats adjust to local time|
|TC-017|Invalid sales category|Wrong category tag|Totals still correct|
|TC-018|Stats with duplicate entries|Same sale appears twice|Deduplicated properly|
|TC-019|Sales with null values|Null entries in stats|Handled or skipped|
|TC-020|Sorted stats descending|Stats are sorted|Highest to lowest|
### Bonus Calculation
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-021|Calculate employee bonuses|Bonus config and stats exist|Correct bonuses are computed|
|TC-022|Invalid bonus percent|Bonus config has string value|Handled gracefully|
|TC-023|Zero bonus percent|All employees have 0%|All bonuses are 0|
|TC-024|Bonus exceeds max cap|High sales and percent|Bonus capped as configured|
|TC-025|Custom bonus override|Employee has override value|Custom value used|
|TC-026|Negative bonus percent|Negative value used|Validation error or ignored|
|TC-027|Missing bonus config field|Config missing `percent`|Function uses default or errors|
|TC-028|Multiple bonus tiers|Tiered logic applied|Highest applicable tier used|
|TC-029|Partial bonus configuration|Some employees missing data|Default or skip applied|
|TC-030|Bonus config is malformed JSON|Corrupted config file|Parse error caught|

### Scheduling
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-031|Generate weekly schedule|Schedule config exists|Schedule is generated correctly|
|TC-032|Shift ends before it starts|Schedule has invalid time|Function throws error|
|TC-033|Missing shiftTimes.json|Schedule is generated|Default or error is triggered|
|TC-034|Roles missing from schedule|Config lacks roles|Error or empty slots returned|
|TC-035|Duplicate schedule entries|Schedule input repeated|No duplicates in result|
|TC-036|Zero shifts scheduled|Empty shift config|No schedule generated|
|TC-037|Multiple roles per shift|Employee with 2 roles|Schedule handles assignment|
|TC-038|Schedule on public holiday|Holiday in calendar|Empty or altered schedule returned|
|TC-039|Edit shift mid-week|Change shift manually|Saved and updated properly|
|TC-040|Double-booked shifts allowed|Two people same shift|Warning or restrict logic applies|

### Discord Reporting
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-041|Post report to Discord|Discord webhook is configured|Report is sent to Discord channel|
|TC-042|Malformed Discord payload|Webhook malformed|Error logged or caught|
|TC-043|Discord message with emoji|Config uses emoji|Message sends correctly|
|TC-044|Multiple Discord channels|Multiple webhooks exist|Message sent to all|
|TC-045|Discord message too long|Message exceeds 2000 chars|Split into multiple messages|
|TC-046|Webhook returns HTTP error|Discord returns 400|Error logged|
|TC-047|Missing Discord webhook config|Config not set|Report function fails gracefully|
|TC-048|Report with no stats|Stats array empty|No message sent|
|TC-049|Report uses outdated names|Employee names stale|Report still renders but may be misleading|
|TC-050|Report formatting for long names|Employee names >20 chars|Report still aligns properly|

###  Configuration & Helpers
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-051|Invalid config JSON|Corrupted config file|Function throws JSON parse error|
|TC-052|Missing optional config fields|Config missing optional fields|Function uses defaults or warns|
|TC-053|Static config never refreshed|Config cached at startup|Cannot reflect updates unless redeployed|
|TC-054|Helper functions crash on null|Null passed into helper|Function returns error or fallback|
|TC-055|Wrong type in config field|Percent is string not number|Type error handled|
|TC-056|Whitespace in config keys|Extra spaces in keys|Trimmed automatically|
|TC-057|Schedule config key misspelled|Typo in config key|Throws error or returns empty|
|TC-058|Roles mismatch between files|Role missing in one file|Warning logged|
|TC-059|Bonus config percent too high|Over 100% configured|Value capped or warned|
|TC-060|Missing Google Sheet ID|Sync function requires sheet ID|Fails gracefully with warning|

### Google Sheets Integration
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-061|Fetch data from Google Sheet|Sheet ID and API key configured|Data successfully fetched from sheet|
|TC-062|Google Sheet API quota exceeded|Quota limit hit|Error is logged and retry skipped|
|TC-063|Missing sheet tab name|Tab name not specified in config|Default or error thrown|
|TC-064|Malformed sheet data|Sheet returns inconsistent rows|Handled with error or skipped rows|
|TC-065|Empty Google Sheet|Sheet has no rows|Function completes without crash|
|TC-066|Headers mismatch|Expected headers don’t match|Warning shown or mapped accordingly|
|TC-067|Sync with read-only sheet|Sheet is not editable|Read-only access works fine|
|TC-068|Unauthorized sheet access|No permissions|Error thrown for 403 access|
|TC-069|Change detection from sheet|Sheet value updated|Change picked up in next sync|
|TC-070|Multiple sheet tabs|Sheet has extra tabs|Correct tab accessed as configured|

### Staff / Employees
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-071|Parse staff roles correctly|Employee JSON file present|Roles are mapped successfully|
|TC-072|Unknown role in JSON|Role not recognized|Handled gracefully or skipped|
|TC-073|Duplicate staff entry|Employee name appears twice|Deduplication or warning occurs|
|TC-074|Empty staff list|No employees in config|Handled without crash|
|TC-075|Wrong data type for role|Role is a number not string|Throws validation error|
|TC-076|Staff name with special characters|Name contains `@` or `-`|Parsed and shown correctly|
|TC-077|Employee name case sensitivity|`Oksana` vs `oksana`|Handled as same or flagged|
|TC-078|Staff record missing fields|Missing 'role' field|Error thrown or skipped|
|TC-079|Long staff list|50+ employees|Parsed correctly without slowdown|
|TC-080|Staff bonus override applied|Override exists in JSON|Bonus logic reflects correctly|

### Data Merging & Reconciliation
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-081|Merge multiple JSON configs|Files are properly formatted|Merged into one combined config|
|TC-082|Conflicting keys in merge|Same key with different value|Last write wins or logged conflict|
|TC-083|Empty file during merge|One file has no entries|Still completes without crash|
|TC-084|Non-JSON file included|File format invalid|Throws error or skips|
|TC-085|Merge null and non-null|Null values present|Handled safely|
|TC-086|Merge duplicate product IDs|Same ID in different files|Handled with override or warning|
|TC-087|Deep merge nested objects|Nested fields present|Preserves correct structure|
|TC-088|Merge with extra unknown keys|Unexpected keys exist|Kept or ignored based on logic|
|TC-089|Large merge with 1k+ keys|Massive config merge|Performance holds under 2s|
|TC-090|Scheduled daily merge works|Run after 24h|Merge job runs automatically|

### Miscellaneous Utilities & Admin
|ID|Test Case Description|Precondition|Outcome|
|-|-|-|-|
|TC-091|Run full update pipeline|All configs and triggers valid|Entire process completes without error|
|TC-092|Invalid cron expression|Wrong schedule in automation|Error logged clearly|
|TC-093|Dry run mode for sync|Dry-run flag set|Sync runs without data change|
|TC-094|Preview data before applying|Preview flag used|Shows changes without writing|
|TC-095|CLI fails gracefully|Invalid argument passed|Helpful error shown|
|TC-096|Timezone shift in UI vs config|Poster data UTC, config local|Converted properly|
|TC-097|Trigger run manually|User clicks "Run"|Job initiates immediately|
|TC-098|Logs older than 30 days purged|Log rotation enabled|Old logs deleted successfully|
|TC-099|Function responds in under 2s|Trigger with normal data|Executes within threshold|
|TC-100|All modules run without crash|All configs present|No uncaught exceptions|

### Defect List
|ID|Description|Precondition|Expected Outcome|Severity|Module|
|-|-|-|-|-|-|
|D-001|Poster sync fails silently|Poster unavailable|Retry or error message shown|High|Poster API|
|D-002|Bonus calculation accepts string input|Bonus percent is string|"NaN" or error logged|Medium|Bonus|
|D-003|Discord webhook not validated|Webhook URL invalid|Error message or fallback|Medium|Reporting|
|D-004|Empty sales data causes crash|Empty sales.json|Returns 0s or warning|High|Stats|
|D-005|No validation for schedule time|End time before start|Validation error shown|High|Schedule|
|D-006|Missing roles not logged|Role not found in config|Error or warning logged|Medium|Schedule|
|D-007|Poster items not trimmed|Whitespace in IDs|Leads to mismatch|Low|Sync|
|D-008|Config corruption not handled|JSON parse error|Catches and logs error|Medium|Config|
|D-009|Discord messages exceed limit|>2000 characters|Message should split|Medium|Reporting|
|D-010|Unknown shift types not skipped|Schedule has invalid key|Crashes or misassigns|Medium|Schedule|
|D-011|Wrong discount calculation|Wrong math in bonus logic|Bonus miscalculated|High|Bonus|
|D-012|No error on failed Google Sheet sync|Sheet unreachable|Should log or warn|Medium|Sheets|
|D-013|Missing timezone support|All times UTC|Needs localtime conversion|Medium|Stats|
|D-014|Stats calculation double-counts|Multiple entries from same sale|Should deduplicate|High|Stats|
|D-015|Invalid percent value accepted|Negative bonus percent|Should validate input|High|Bonus|
|D-016|Poster API error ignored|403 Forbidden returned|Should stop and log|High|Poster|
|D-017|Stats chart breaks with nulls|Stats array has nulls|UI breaks or crashes|Medium|Stats|
|D-018|No default value fallback|Missing optional config|Function throws error|Low|Config|
|D-019|Multiple webhook errors not logged|Fails on all sends|No log or retry|Medium|Reporting|
|D-020|Schedule allows >1 person per shift|Double-booked shifts|Should restrict or warn|Medium|Schedule|
|D-021|Helper functions don’t validate input|Nulls passed in|Functions crash|Medium|Helpers|
|D-022|No retries on Poster timeout|API call hangs|Retry should be attempted|Medium|Poster|
|D-023|Report uses outdated names|Old employee names in config|Needs sync/update|Low|Reporting|
|D-024|Inventory sync ignores price mismatch|Price differs in Poster|Flag or log difference|Low|Sync|
|D-025|Static config never refreshed|Config stored on deploy|Dynamic config support needed|Medium|General|





