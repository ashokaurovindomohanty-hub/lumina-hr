# Backend API Reference — Lumina HR

## Authentication

All endpoints require Internet Identity sign-in. The caller's principal is automatically embedded in the request context.

---

## Employee Service

### `listEmployees() -> [Employee]`
List all employees in the system.

### `getEmployee(id: EmployeeId) -> ?Employee`
Get a single employee by ID.

### `getMyEmployeeRecord() -> ?Employee`
Get signed-in user's employee record.

### `updateMyProfile(bio?, skills[], contactInfo) -> Result<Employee>`
Update your own profile information.

---

## Leave Service

### `listMyLeaveRequests() -> [LeaveRequest]`
Get all leave requests for signed-in user.

### `getMyLeaveBalance() -> ?LeaveBalance`
Get current leave balance (vacation/sick/personal).

### `createLeaveRequest(type, startDate, endDate, halfDay?, reason?) -> Result<LeaveRequest>`
Create a new leave request.

### `cancelLeaveRequest(id) -> Result<LeaveRequest>`
Cancel your own leave request.

---

## Announcement Service

### `listAnnouncements() -> [Announcement]`
List all announcements.

### `getAnnouncement(id) -> ?Announcement`
Get a single announcement.

### `createAnnouncement(title, body, category) -> Result<Announcement>`
Post a new announcement.

### `updateAnnouncement(id, title, body, category) -> Result<Announcement>`
Update an announcement (author only).

### `deleteAnnouncement(id) -> Result<()>`
Delete an announcement (author only).

---

## AI Service

### `isMyOpenAIConfigured() -> Bool`
Check if OpenAI API key is set.

### `setMyOpenAIApiKey(key) -> ()`
Store encrypted OpenAI API key.

### `clearMyOpenAIApiKey() -> ()`
Remove stored API key.

### `draftAnnouncement(topic, category, tone?) -> Text`
Generate announcement text via AI.

### `summarizeProfile(employeeId) -> Text`
Generate AI colleague summary.

### `answerQuestion(question) -> Text`
Get AI-powered HR Q&A responses.

---

## Error Types

```
#notFound       — Resource not found
#unauthorized   — Not signed in
#forbidden      — Not authorized
#invalidInput   — Input validation failed
#alreadyExists  — Duplicate resource
#aiNotConfigured — OpenAI key not set
```

---

**Full API documentation in source code.**