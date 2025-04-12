## Manual Test Suite
### Authentication
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-001 | Verify login with valid credentials | User has an account | User logs in successfully |
| TC-002 | Verify login with wrong password | User has an account | Error message shown |
| TC-003 | Login with non-existing user | No such account exists | "User not found" displayed |
| TC-004 | Check session token creation | User logs in | Token is stored securely |
| TC-005 | Token expiration test | User remains idle | Session times out |
| TC-006 | Login with empty fields | User opens login form | Validation errors shown |
| TC-007 | Validate email format on login | User enters invalid email | Email format error shown |
| TC-008 | Verify password minimum length | User enters short password | Warning displayed |
| TC-009 | Forgot password functionality | User clicks "Forgot password" | Reset link is sent |
| TC-010 | Login after password reset | User resets password | Login works with new password |
| TC-011 | Multiple failed logins | User fails repeatedly | Account is temporarily locked |
| TC-012 | Login on multiple devices | User logs in on phone & desktop | Sessions persist in both |
| TC-013 | Logout clears session | User clicks logout | Token/session is removed |
| TC-014 | Redirection after logout | User logs out | Redirected to login page |
| TC-015 | Prevent session hijacking | Session is reused elsewhere | Access denied |
### GraphQL Operations
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-016 | Execute valid GraphQL query | User is authenticated | Correct data returned |
| TC-017 | Query without authentication | User is logged out | Access denied message |
| TC-018 | Malformed GraphQL query | User submits broken syntax | Syntax error shown |
| TC-019 | Request non-existent field | User queries missing property | "Field not found" error |
| TC-020 | Validate query response structure | Valid query sent | Expected JSON structure returned |
| TC-021 | Missing required param in mutation | Mutation missing param | Validation error shown |
| TC-022 | GraphQL pagination test | User requests paginated data | Paginated result returned |
| TC-023 | Apply GraphQL filter | Query with filter param | Only matching items returned |
| TC-024 | Test sorting in GraphQL query | Query with sort param | Sorted data returned |
| TC-025 | Update profile via mutation | Authenticated user | Profile is updated |
| TC-026 | Unauthorized mutation attempt | User not logged in | Access denied |
| TC-027 | Nested queries support | Query with nested objects | Nested data returned correctly |
| TC-028 | Mutation returns updated object | Mutation executed | Updated object in response |
| TC-029 | Invalid enum in mutation | Wrong enum sent | Error returned |
| TC-030 | Query under load | Many users query data | Acceptable response time |
### HTTP Endpoints
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-031 | GET request to valid endpoint | User sends GET | 200 OK and correct data |
| TC-032 | POST request with valid payload | User submits data | 201 Created returned |
| TC-033 | PUT request to update record | Resource exists | 200 OK and updated record |
| TC-034 | DELETE request with valid ID | User deletes item | 204 No Content returned |
| TC-035 | Missing headers in request | Send request without headers | 400 Bad Request |
| TC-036 | Invalid endpoint URL | Access non-existent endpoint | 404 Not Found |
| TC-037 | Simulate request timeout | Server hangs | Timeout error shown |
| TC-038 | CORS configuration test | Cross-origin request sent | Request allowed |
| TC-039 | Send payload >1MB | Oversized request sent | 413 Payload Too Large |
| TC-040 | Use unsupported HTTP method | Use PATCH where not allowed | 405 Method Not Allowed |
| TC-041 | Check content-type returned | Make API call | Response is JSON |
| TC-042 | Input validation on POST | Send invalid fields | 422 Unprocessable Entity |
| TC-043 | Rate-limiting enforcement | Rapid repeated requests | 429 Too Many Requests |
| TC-044 | Unauthorized API request | Send without token | 401 Unauthorized |
| TC-045 | Enforce HTTPS | User tries HTTP | Redirect to HTTPS or reject |
### MongoDB Integration
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-046 | Insert document to MongoDB | Valid document | Document saved |
| TC-047 | Insert invalid MongoDB document | Missing required field | Validation error |
| TC-048 | Find with simple filter | Existing record queried | Result returned |
| TC-049 | Find by ID | Valid ObjectID given | Document returned |
| TC-050 | Invalid ID in query | Use wrong ObjectID | Error or empty result |
| TC-051 | Update existing document | Valid update operation | Changes applied |
| TC-052 | Update non-existing ID | ID not in DB | No changes made |
| TC-053 | Delete document by ID | Existing doc | Document deleted |
| TC-054 | Compound filter query | Filter on 2 fields | Matches returned |
| TC-055 | Insert nested document | Nested structure provided | Insert succeeds |
| TC-056 | Use indexed query | Query on indexed field | Fast result |
| TC-057 | Field projection test | Query with specific fields | Only selected fields returned |
| TC-058 | Aggregation pipeline execution | Run pipeline stages | Result calculated correctly |
| TC-059 | Insert duplicate _id | Reuse existing ID | Conflict error |
| TC-060 | Insert large document (near 16MB) | Large doc sent | Insert succeeds or size error |
### Functions & Triggers
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-061 | Insert triggers Realm function | New record added | Trigger executes |
| TC-062 | Update triggers Realm function | Modify existing doc | Update trigger fires |
| TC-063 | Delete triggers Realm function | Delete a doc | Trigger runs post-delete |
| TC-064 | Function returns static value | Call function | Expected static output |
| TC-065 | Function returns DB data | Function runs query | Result returned |
| TC-066 | Function handles invalid input | Send null or empty | Error handled gracefully |
| TC-067 | RBAC for function execution | Restricted role used | Access denied |
| TC-068 | Parameterized function call | Pass arguments | Function processes correctly |
| TC-069 | Chain functions A and B | Call A -> B | Both execute sequentially |
| TC-070 | Long function times out | Execute long-running function | Timeout error returned |
| TC-071 | Function returns object | Function output is object | Object returned |
| TC-072 | Disable trigger temporarily | Trigger turned off | No execution occurs |
| TC-073 | Trigger logs error | Force trigger failure | Error logged correctly |
| TC-074 | Conditional logic in function | Pass condition true/false | Correct branch executes |
| TC-075 | Check return types in function | Execute different outputs | Correct type returned |
### Data Sync & Replication
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-076 | Sync local changes to remote | Make change offline | Sync pushes update |
| TC-077 | Remote update syncs locally | Update on server | Local reflects change |
| TC-078 | Conflict resolution logic | Edit same field both ends | Resolution strategy applied |
| TC-079 | Network loss during sync | Disconnect mid-sync | Retry or error shown |
| TC-080 | Disable sync | Turn off sync | No updates transferred |
| TC-081 | Retry sync mechanism | Simulate sync failure | Retry attempts made |
| TC-082 | Field filter in sync | Sync with include list | Only selected fields synced |
| TC-083 | Monitor bandwidth usage | Perform many syncs | Bandwidth stays within limits |
| TC-084 | Auto-sync interval test | Enable auto-sync | Syncs occur at correct intervals |
| TC-085 | Encrypted sync traffic | Sniff sync traffic | Data is encrypted |
### UI/UX Functionality
|ID|Test Case Description|Precondition|Expected Outcome|
|-|-|-|-|
| TC-086 | Login form loads correctly | Page is loaded | All elements visible |
| TC-087 | Input validation on form | Enter bad input | Warnings shown |
| TC-088 | Show/hide password toggle works | Toggle button clicked | Password visibility changes |
| TC-089 | Navigation between views | Click menu items | Page switches correctly |
| TC-090 | Dashboard loads after login | User logs in | Dashboard content shown |
| TC-091 | Loading spinner shows | Start loading action | Spinner is visible |
| TC-092 | Buttons trigger actions | Click action button | Correct action fires |
| TC-093 | Form feedback after submit | Submit valid form | Success or error message shown |
| TC-094 | Data table renders properly | Table loads | Data aligned & visible |
| TC-095 | Modal open/close works | Click open/close buttons | Modal shows and hides |
| TC-096 | Dropdown filters data | Select filter | Data updates live |
| TC-097 | All labels translated | Open any page | Labels shown in Ukrainian |
| TC-098 | Mobile layout responsiveness | Open on small screen | Layout adapts properly |
| TC-099 | Theme persists after reload | Set theme | Reload keeps theme |
| TC-100 | Session timeout redirect | Idle user for long | Redirects to login |
### Defect List
|ID|Title|Description|Severity|Module|
|-|-|-|-|-|
| D-001 | Login form accepts empty fields | User is on login page | Form submits without warning | High | UI/Auth |
| D-002 | Weak passwords allowed | User attempts registration | No warning shown | High | Auth |
| D-003 | Alerts remain untranslated | Trigger an error message | Message appears in English | Medium | UI |
| D-004 | No spinner on long GraphQL query | User executes slow query | UI hangs without feedback | Medium | UI/GraphQL |
| D-005 | GraphQL allows unauthenticated access | Not logged in | Query succeeds | Critical | GraphQL |
| D-006 | Duplicate POST submissions accepted | User submits form twice | Both requests processed | Medium | HTTP API |
| D-007 | No rate-limiting on login | Rapid login attempts | All are accepted | Critical | Auth/API |
| D-008 | Token stored in localStorage | User logs in | Token stored insecurely | High | Auth |
| D-009 | No field-level GraphQL restrictions | User runs query | Gets restricted data | High | GraphQL |
| D-010 | Functions crash on null input | Call function with null param | Function fails silently | High | Functions |
| D-011 | Raw JSON on HTTP 500 error | Trigger server error | Raw response shown | Medium | API |
| D-012 | Unstructured logs from Realm functions | Trigger error in function | Log lacks clarity | Low | Backend |
| D-013 | No confirmation before destructive action | Click delete | Action happens instantly | Medium | UI |
| D-014 | Submit button not disabled during request | Click rapidly | Double request sent | Low | UI |
| D-015 | Date/time not localized | View timestamp | Shown in UTC only | Medium | UI |
| D-016 | Trigger doesn't fire on update | Update record | No trigger executed | High | MongoDB Trigger |
| D-017 | No sync error UI feedback | Sync fails | User sees no warning | Medium | Sync |
| D-018 | CSRF protection missing | Send request from another origin | Request is accepted | Critical | API |
| D-019 | Tooltip broken in Firefox | Hover element in Firefox | Tooltip doesn’t show | Low | UI |
| D-020 | Mobile layout breaks login view | Open login on phone | Labels overlap | High | UI |
| D-021 | Special characters break filters | Search with `@` or `%` | No results shown | Medium | UI |
| D-022 | GraphQL exposes `_id` fields | Query data | Internal IDs visible | Medium | GraphQL |
| D-023 | Large API payload crashes endpoint | Send huge payload | Server crashes or hangs | High | API |
| D-024 | Inconsistent async/await usage | Call async function | Promise unhandled | Medium | Functions |
| D-025 | No user action audit logs | Perform changes | No activity record saved | Medium | Backend/Security |




