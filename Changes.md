# Changes.md

## Challenge: Access Denied, Apparently | Challenge #8

### Initial Investigation

I created two accounts:

* Account A (Alice)
* Account B (Bob)

I logged in as Alice and created a private event.

Then I logged in as Bob and tested access to Alice's event.

### Observed Issues

#### 1. Unauthorized Event Discovery

**Problem**

Bob could see events created by Alice even when he was not invited.

**Discovery**

I logged in as Bob and opened the event list. Events belonging to other users were visible.

**Risk**

Private events were exposed to all authenticated users.

**Fix**

Updated `GET /api/events` to return only events where:

* User is the creator, OR
* User is included in `invitedEmails`

**Result**

Users now only see events they own or are invited to.

---

#### 2. Private Detail Disclosure

**Problem**

Any authenticated user could access event details using the event ID.

**Discovery**

Bob was able to open Alice's event directly through `/api/events/:id`.

**Risk**

Private event information such as title, description, date, and guest list could be exposed.

**Fix**

Added authorization checks before returning event details.

Access is allowed only when:

* User is the creator, OR
* User is invited

Otherwise the API returns:

```http
403 Forbidden
```

**Result**

Unauthorized users cannot access private event details.

---

#### 3. RSVP Gatekeeping Bypass

**Problem**

Any authenticated user could RSVP to any event.

**Discovery**

Bob successfully RSVPed to an event he was not invited to.

**Risk**

Uninvited users could join private events.

**Fix**

Added invitation validation before recording RSVPs.

Added duplicate RSVP protection.

**Result**

Only invited users can RSVP and duplicate RSVPs are blocked.

---

#### 4. Unauthorized Data Deletion

**Problem**

Any authenticated user could delete any event.

**Discovery**

Bob was able to delete Alice's event.

**Risk**

Users could destroy data they do not own.

**Fix**

Added ownership validation.

Only the event creator can delete the event.

Unauthorized users receive:

```http
403 Forbidden
```

**Result**

Events can only be deleted by their creator.

---

#### 5. Misleading UI

**Problem**

RSVP and Delete buttons were displayed to all logged-in users.

**Discovery**

Bob could see action buttons even when he lacked permission.

**Risk**

The UI encouraged users to perform actions they should not be allowed to perform.

**Fix**

Used authorization flags returned by the backend:

* `isInvited`
* `isCreator`

Implementation of conditional rendering:

* RSVP button shown only to invited users who have not already RSVPed.
* Delete button shown only to event creators.

**Result**

The UI now reflects actual permissions.

---

## Final Verification

### Account B (Not Invited)

* Cannot see private event in event list ✅
* Cannot access private event details ✅
* Cannot RSVP ✅
* Cannot delete event ✅
* Cannot see unauthorized buttons ✅

### Invited User

* Can view event ✅
* Can RSVP once ✅

### Event Creator

* Can view event ✅
* Can delete event ✅

---

## Summary

Implemented authorization checks across backend and frontend to enforce:

* Resource-level access control
* Invitation-based event visibility
* Ownership-based deletion
* Protected RSVP functionality
* Permission-aware UI rendering

The application now correctly distinguishes authentication from authorization and prevents unauthorized access to private resources.
