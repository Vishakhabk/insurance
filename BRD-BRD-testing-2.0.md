BRD-testing
Version: 2.0
## 1. Document Control
FieldDetails
Document TitleBusiness Requirements Document (BRD)
Project NameADOtoDEVx
Version2.0
StatusDraft
Prepared ByGuna
Date2026-11-18
Source BasisProject Information, Canonical Source Requirements, and
Organizational Guidelines provided in retrieval
Document PurposeTo document the business requirements, scope, stakeholders,
and solution expectations for the ADOtoDEVx healthcare
appointment management system to support analysis,
alignment, and delivery decisions. [S1][S4]
## 2. Executive Summary
ADOtoDEVx is a healthcare system intended to support appointment management between
patients and doctors within a hospital context. The business problem described in the
source is the need for a system that enables patients to book, reschedule, and cancel
appointments with doctors based on doctor availability, while also providing visibility into
doctor profiles, available time slots, appointment details, and booking confirmations. The
same solution must also support doctors in managing their schedules and accessing patient
appointment information, and enable administrators to monitor and manage appointments
across the hospital. [S1][S4]
The proposed solution is a centralized appointment management system serving three
primary user groups: patients, doctors, and administrators. Patients use the system to
identify suitable doctors, review availability, and manage their appointment lifecycle. Doctors
use the system to manage schedules and review appointment-related patient information.
Administrators use the system to oversee and manage appointment activity across the
hospital. [S1][S2][S3][S4]
At a high level, the scope includes appointment booking, rescheduling, cancellation, viewing
doctor profiles, viewing available time slots, viewing appointment details, issuing booking
confirmations, doctor schedule management, doctor access to patient appointment
information, and administrative monitoring and management of appointments across the
hospital. These capabilities collectively support more coordinated appointment handling and
visibility for all stated user groups. [S1][S4]
## ASTRA

The expected business value evidenced by the source is improved operational support for
appointment coordination across patients, doctors, and hospital administrators through a
shared system of record for appointment availability and status. The expected outcomes
supported by the source are the availability of appointment self-service for patients,
schedule management support for doctors, and hospital-level appointment oversight for
administrators. Governance in the source is role-based, with distinct user groups interacting
with the system according to their responsibilities: patients manage their own appointments,
doctors manage schedules and access patient appointment information, and administrators
monitor and manage appointments across the hospital. [S1][S2][S3][S4]
## 3. Purpose and Scope
3.1 Purpose
This BRD defines the business requirements for ADOtoDEVx and provides a structured
basis for understanding the intended appointment management capabilities, user roles, and
## scope of delivery for the healthcare system. It supports stakeholder alignment, requirements
analysis, and subsequent solution design and implementation planning for the appointment-
related functions described in the source. [S1][S4]
3.2 In Scope
In-Scope ItemDescriptionSource / Traceability
Patient appointment bookingPatients can book
appointments with doctors
based on doctor availability.
## [S1][S4]
Patient appointment
rescheduling
Patients can reschedule
existing appointments based
on doctor availability.
## [S1][S4]
Patient appointment
cancellation
Patients can cancel existing
appointments.
## [S1][S4]
Doctor profile viewingPatients can view doctor
profiles.
## [S1][S4]
Available time slot viewingPatients can view available
doctor time slots.
## [S1][S4]
Appointment detail viewingPatients can view appointment
details.
## [S1][S4]
Booking confirmation viewingPatients can view booking
confirmations.
## [S1][S4]
Patient medical history viewingPatients can view their own
medical history, including
previous diagnoses and
treatments.
## [S2]
Appointment remindersPatients can receive
appointment reminders
through email or SMS
notifications.
## [S1][S5]
## ASTRA

In-Scope ItemDescriptionSource / Traceability
Online consultation fee
payments
Patients can make online
payments for consultation fees.
## [S2][S5]
Doctor schedule managementDoctors can manage their
schedules.
## [S1][S4]
Doctor access to patient
appointment information
Doctors can access patient
appointment information
related to appointments.
## [S1][S4]
Digital prescription
management
Doctors can upload and
maintain digital prescriptions
for patients.
## [S3]
Administrative appointment
oversight
Administrators can monitor
appointments across the
hospital.
## [S1][S4]
Administrative appointment
management
Administrators can manage
appointments across the
hospital.
## [S1][S4]
Admission and discharge
record management
Hospital staff can manage
patient admission and
discharge records.
## [S4]
User groupsThe intended users are
patients, doctors,
administrators, and hospital
staff.
## [S2][S3][S4]
3.3 Out of Scope
Out-of-Scope ItemDescriptionSource / Traceability
Explicit exclusionsNo explicit out-of-scope
exclusions are stated in the
source materials. Based on
accepted in-scope
functionality, patient medical
history viewing, doctor digital
prescription management,
online consultation fee
payments, and hospital staff
management of patient
admission and discharge
records are treated as in
## scope rather than excluded.
Inferred from accepted FR-12
to FR-15; [S2] [S3] [S4] [S5]
Future phases or roadmap
items
Not specified in source. No
accepted feedback identifies
these capabilities as future-
phase items.
Not specified in source
## ASTRA

Out-of-Scope ItemDescriptionSource / Traceability
Deferred capabilitiesNot specified in source. No
accepted feedback indicates
deferral of the added
capabilities covered by FR-12
to FR-15.
Not specified in source
3.4 Definitions and Acronyms
Term / AcronymDefinitionSource / Traceability
ADOtoDEVxProject name for the
healthcare system described
in the source.
## [S5]
Healthcare systemThe system intended to
support appointment booking,
rescheduling, cancellation,
schedule management, and
appointment oversight.
## [S1][S5]
PatientA target user who books,
reschedules, cancels, and
views appointment-related
information.
## [S1][S2][S3]
DoctorA target user who manages
schedules and accesses
patient appointment
information.
## [S1][S2][S3]
AdministratorA target user who monitors
and manages appointments
across the hospital.
## [S1][S2][S3]
AppointmentA scheduled interaction
between a patient and a
doctor managed through the
system.
## [S1][S4]
AvailabilityThe doctor time slots used to
determine whether an
appointment can be booked or
rescheduled.
## [S1][S4]
Booking confirmationThe confirmation information
presented after appointment
booking.
## [S1][S4]
## 4. Business Objectives and Success Measures
## ASTRA

4.1 Business Goals
Goal IDBusiness GoalSource / Traceability
BG-01Enable patients to book
appointments with doctors
based on doctor availability.
## [S1][S4]
BG-02Enable patients to reschedule
and cancel appointments.
## [S1][S4]
BG-03Provide patients with visibility
into doctor profiles, available
time slots, appointment
details, and booking
confirmations.
## [S1][S4]
BG-04Enable doctors to manage
their schedules.
## [S1][S4]
BG-05Enable doctors to access
patient appointment
information.
## [S1][S4]
BG-06Enable administrators to
monitor and manage
appointments across the
hospital.
## [S1][S4]
4.2 Success Criteria
Success Criterion IDSuccess CriterionSource / Traceability
SC-01Patients are able to complete
appointment booking,
rescheduling, and cancellation
using the system based on
doctor availability.
## [S1][S4]
SC-02Patients are able to view
doctor profiles, available time
slots, appointment details, and
booking confirmations within
the system.
## [S1][S4]
SC-03Doctors are able to manage
their schedules using the
system.
## [S1][S4]
SC-04Doctors are able to access
patient appointment
information in support of
appointment management.
## [S1][S4]
## ASTRA

Success Criterion IDSuccess CriterionSource / Traceability
SC-05Administrators are able to
monitor and manage
appointments across the
hospital.
## [S1][S4]
4.3 KPIs / Metrics
KPI / MetricDefinition /
Measurement
TargetFrequencySource /
Traceability
KPI definitionsNot specified in
source.
Not specified in
source
Not specified in
source
Not specified in
source
Quantitative
targets
Not specified in
source.
Not specified in
source
Not specified in
source
Not specified in
source
Measurement
formulas or
methods
Not specified in
source.
Not specified in
source
Not specified in
source
Not specified in
source
## 5. Stakeholders and Personas
5.1 Stakeholders
StakeholderRoleResponsibilitie
s / Interests
Influence /
Approval
Authority
Source /
Traceability
PatientsEnd usersBook,
reschedule, and
cancel
appointments;
view doctor
profiles,
available time
slots,
appointment
details, and
booking
confirmations.
Influence on
user-facing
appointment
capabilities;
approval
authority not
specified in
source.
## [S1][S2][S3][S4]
DoctorsEnd usersManage
schedules and
access patient
appointment
information.
Influence on
scheduling and
appointment
information
capabilities;
approval
authority not
specified in
source.
## [S1][S2][S3][S4]
## ASTRA

StakeholderRoleResponsibilitie
s / Interests
Influence /
Approval
Authority
Source /
Traceability
AdministratorsOperational
users
Monitor and
manage
appointments
across the
hospital.
Influence on
hospital-wide
appointment
oversight and
management
capabilities;
approval
authority not
specified in
source.
## [S1][S2][S3][S4]
5.2 User Personas
PersonaUser GroupNeedsPain PointsSolution
Interactions
Source /
Traceability
Patient
persona
PatientsNeed to find
doctors, view
availability,
manage appo
intments, and
review
confirmations
and
appointment
details.
Not specified
in source.
Books,
reschedules,
cancels appoi
ntments;
views doctor
profiles,
available
time slots,
appointment
details, and
booking
confirmations.
## [S1][S2][S4]
Doctor
persona
DoctorsNeed to
maintain
schedules
and review
patient
appointment
information.
Not specified
in source.
Manages
schedules
and
accesses
patient
appointment
information.
## [S1][S2][S4]
Administrator
persona
Administrator
s
Need
visibility and
control over
appointments
across the
hospital.
Not specified
in source.
Monitors and
manages
appointments
across the
hospital.
## [S1][S2][S4]
## 6. Requirements
6.1 Functional Requirements
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
FR-01The system shall allow
patients to book
appointments with
doctors based on
doctor availability.
High[S1] [S4]1. Given a patient selects a doctor,
when available time slots exist, then
the system allows the patient to
book one available slot.
## 2. When a booking is submitted,
then the selected appointment is
associated with the chosen doctor
and patient.
## 3. The system shall prevent booking
of a time slot that is not available.
FR-02The system shall allow
patients to reschedule
existing appointments
with doctors based on
doctor availability.
High[S1] [S4]1. Given an existing appointment,
when a patient selects reschedule,
then the system presents available
time slots for the relevant doctor.
## 2. When the patient selects a new
available time slot and confirms,
then the appointment details are
updated to the new date/time.
## 3. The system shall prevent
rescheduling to a time slot that is
not available.
FR-03The system shall allow
patients to cancel
existing appointments.
High[S1] [S4]1. Given an existing appointment,
when a patient requests
cancellation, then the system marks
the appointment as cancelled.
## 2. After cancellation, the
appointment shall no longer remain
in its prior active scheduled state.
## 3. The patient shall be able to view
the updated appointment status
after cancellation.
FR-04The system shall allow
patients to view doctor
profiles.
Mediu
m
[S1] [S4]1. When a patient selects a doctor,
then the system displays that
doctor's profile information.
## 2. The patient shall be able to
access doctor profile information
before booking an appointment.
## 3. Doctor profile information
displayed shall correspond to the
selected doctor.
FR-05The system shall allow
patients to view
available doctor time
slots.
High[S1] [S4]1. When a patient views a doctor's
availability, then the system displays
available time slots for that doctor.
## 2. Available time slots shown shall
be usable for booking or
rescheduling actions.
## 3. The displayed time slots shall
reflect current doctor availability.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
FR-06The system shall allow
patients to view
appointment details.
Mediu
m
[S1] [S4]1. When a patient opens an
appointment record, then the
system displays the appointment
details.
## 2. Appointment details displayed
shall correspond to the selected
appointment.
## 3. Updated appointment details
shall be viewable after a reschedule
or cancellation action.
FR-07The system shall allow
patients to view
booking confirmations.
Mediu
m
[S1] [S4]1. When an appointment booking is
completed, then the system
provides a booking confirmation.
## 2. The patient shall be able to view
the booking confirmation after the
booking transaction.
## 3. The booking confirmation shall
correspond to the booked
appointment.
FR-08The system shall allow
doctors to manage
their schedules.
High[S1] [S4]1. The system shall provide doctors
with access to their schedule
information.
## 2. When a doctor updates schedule
availability, then the updated
schedule is reflected for
appointment management use.
## 3. Schedule management changes
shall affect appointment availability
presented to users where applicable.
FR-09The system shall allow
doctors to access
patient appointment
information.
High[S1] [S4]1. When a doctor views
appointment information, then the
system displays patient appointment
information associated with that
doctor's appointments.
## 2. The doctor shall be able to
access appointment information
needed for scheduled
appointments.
## 3. The information displayed shall
correspond to the selected patient
appointment record.
FR-10The system shall allow
administrators to
monitor appointments
across the hospital.
High[S1] [S4]1. The system shall provide
administrators with visibility into
appointment records across the
hospital.
## 2. When administrators review
appointment activity, then
appointment information is available
at hospital scope.
## 3. Administrator monitoring shall not
be limited to a single doctor's
schedule.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
FR-11The system shall allow
administrators to
manage appointments
across the hospital.
High[S1] [S4]1. The system shall provide
administrators with access to
appointment management functions
across the hospital.
## 2. When an administrator updates
an appointment, then the updated
appointment information is reflected
in the system.
## 3. Administrator management
capabilities shall apply across
hospital appointments rather than a
single patient-only or doctor-only
view.
FR-12The system shall allow
patients to view their
medical history,
including previous
diagnoses and
treatments.
High[S2]1. When an authorized patient
opens their medical history, then the
system displays that patient's
previous diagnoses and
treatments.
## 2. The system shall restrict patients
to viewing only their own medical
history records.
## 3. The medical history information
displayed shall correspond to
records stored for the authenticated
patient.
FR-13The system shall allow
doctors to upload and
maintain digital
prescriptions for
patients.
High[S3]1. When an authorized doctor
uploads a digital prescription for a
patient, then the system stores the
prescription and associates it with
the selected patient.
## 2. The doctor shall be able to
update maintained digital
prescriptions as needed.
## 3. Prescription records displayed or
updated shall correspond to the
selected patient and prescription
entry.
FR-14The system shall allow
patients to make
online payments for
consultation fees.
High[S2] [S5]1. When a patient initiates payment
for a consultation fee, then the
system allows the patient to submit
an online payment transaction.
## 2. Upon successful payment, the
system shall record the payment
status and associate it with the
relevant consultation or
appointment.
## 3. If a payment attempt fails, then
the system shall indicate that the
payment was not completed
successfully.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
FR-15The system shall allow
hospital staff to
manage patient
admission and
discharge records.
Mediu
m
[S4]1. When authorized hospital staff
create or update an admission
record, then the system stores the
admission details for the patient.
## 2. When authorized hospital staff
create or update a discharge record,
then the system stores the
discharge details for the patient.
## 3. Admission and discharge records
shall correspond to the selected
patient record.
FR-16The system shall allow
patients to receive
appointment reminders
through email or SMS
notifications.
Mediu
m
[S1] [S5]1. When an appointment reminder is
due, then the system sends a
reminder to the patient through
email or SMS.
## 2. The reminder shall correspond to
the patient's scheduled appointment
details.
## 3. The patient shall be able to
receive appointment reminders
through at least one supported
notification channel of email or SMS.
6.2 Non-Functional Requirements
IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
NFR-01The system shall
enforce role-
appropriate access by
supporting distinct
usage for patients,
doctors,
administrators, and
authorized hospital
staff according to the
functions described in
the source.
High[S1] [S2]
## [S3] [S4]
## 1. Patients shall be able to access
patient functions for appointment
management, medical history
viewing, payment-related actions,
and viewing appointment-related
information.
## 2. Doctors shall be able to access
schedule management, patient
appointment information functions,
and digital prescription maintenance
functions.
## 3. Administrators shall be able to
access hospital-wide appointment
monitoring and management
functions.
## 4. Authorized hospital staff shall be
able to access patient admission
and discharge record management
functions.
## 5. Users shall not be presented with
functions outside the role
capabilities stated in the source.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
NFR-02The system shall
maintain appointment
availability consistency
so that booking and
rescheduling actions
are based on current
doctor availability.
High[S1] [S4]1. When availability changes, then
subsequent booking and
rescheduling actions shall use the
updated availability.
## 2. A time slot unavailable at the time
of submission shall not be
confirmed for booking or
rescheduling.
## 3. Availability presented to users
shall align with doctor schedule
information managed in the system.
NFR-03The system shall
provide confirmation
visibility for completed
booking actions.
Mediu
m
[S1] [S4]1. When a booking is completed,
then a booking confirmation is
available to the patient.
## 2. The confirmation shall be
retrievable as part of the patient's
appointment-related information.
## 3. The confirmation shall
correspond to the completed
booking record.
NFR-04The system shall
protect payment
transactions and
payment-related data
for online consultation
fee payments.
High[S2] [S5]1. Payment information shall be
transmitted and processed through
a secure mechanism.
## 2. The system shall record the
payment transaction outcome for
each online consultation fee
payment attempt.
## 3. Authorized users shall be able to
view payment status for completed,
failed, or pending transactions as
applicable.
## 4. Payment-related actions shall be
auditable to support transaction
traceability.
NFR-05The system shall
provide timely delivery
of appointment
reminders through
email or SMS
notifications.
Mediu
m
[S1] [S5]1. When an appointment reminder is
scheduled, the system shall
generate a reminder message
through the configured email or
SMS channel.
## 2. Reminder delivery status shall be
trackable by the system or
supporting service where such
status is available.
## 3. Reminder content shall
correspond to the correct patient
and appointment record.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
NFR-06The system shall
preserve the integrity
and retrievability of
patient medical history,
digital prescriptions,
and admission and
discharge records.
High[S2] [S3]
## [S4]
## 1. Patient medical history records,
including previous diagnoses and
treatments, shall remain associated
with the correct patient record.
## 2. Digital prescriptions uploaded
and maintained by doctors shall be
retrievable for the applicable
patient.
## 3. Patient admission and discharge
records managed by hospital staff
shall remain complete and
retrievable within the system.
## 4. Updates to these records shall
not overwrite or misassociate
another patient's information.
6.3 Technical Requirements
IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
TR-01The solution shall
operate as a
healthcare system that
supports appointment
management for
patients, doctors, and
administrators.
High[S1] [S2]
## [S3] [S4]
## 1. The implemented solution shall
provide functions for patients,
doctors, and administrators.
## 2. Appointment management
capabilities shall be available within
the same healthcare system
context.
## 3. The system shall support hospital
appointment operations described in
the source.
TR-02The system shall
maintain doctor
availability data in a
manner that supports
booking, rescheduling,
schedule
management, and
appointment oversight
functions.
High[S1] [S4]1. Doctor availability shall be
available for use during patient
booking and rescheduling actions.
## 2. Doctor schedule management
updates shall be reflected in
availability used by the system.
## 3. Availability data shall support
administrative monitoring and
management of appointments
where applicable.
TR-03The system shall
maintain appointment
records in a manner
that supports viewing
appointment details,
booking confirmations,
doctor access, and
administrator oversight.
High[S1] [S4]1. Appointment records shall be
viewable as appointment details for
patients.
## 2. Booking confirmations shall be
associated with the relevant
appointment record.
## 3. Doctors and administrators shall
be able to access appointment
information appropriate to their
stated functions.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
TR-04The system shall
provide secure storage
and retrieval
capabilities for digital
prescription records,
including support for
doctors to upload,
update, and maintain
prescriptions for
patients.
High[S3]1. Authorized doctor users shall be
able to upload a digital prescription
and associate it with the relevant
patient record.
## 2. The system shall allow authorized
doctor users to update and maintain
existing digital prescription records.
## 3. Stored digital prescriptions shall
be retrievable for permitted system
workflows and users according to
role-based access controls.
TR-05The system shall
enforce role-based
technical access
controls so that only
authorized doctor
users can create or
modify digital
prescriptions, while
other access to
prescription records is
restricted to permitted
roles.
High[S3]1. Users without doctor
authorization shall be prevented
from creating or editing digital
prescriptions.
## 2. Access to prescription records
shall be granted only according to
configured user roles and
permissions.
## 3. Prescription create and update
actions shall execute only for
authenticated users with the
required authorization.
6.4 Integration Requirements
The following integration requirements capture connectivity, data exchange, API, payment,
prescription-related external-system expectations, and other external-system interactions
from the canonical source requirements.
IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
IR-01ADOtoDEVx shall
support the source-
described system-to-
system connectivity,
authentication
exchange, data
exchange,
synchronization, and
external service
interactions.
Mediu
m
[S1]Acceptance criteria not specified in
source
IR-02ADOtoDEVx shall
integrate with or
support external
services required to
deliver appointment
reminders through
email or SMS
notification channels.
Mediu
m
## FR-16,
## [S1] [S5]
Appointment reminder messages
can be triggered and delivered
through configured email and/or
SMS channels.
## ASTRA

IDRequirement
Description
Priorit
y
Source /
Traceabili
Acceptance Criteria
IR-03ADOtoDEVx shall
integrate with a
payment gateway or
equivalent external
payment service to
enable patients to
make online payments
for consultation fees.
HighFR-14,
## [S2] [S5]
Patients can complete a
consultation fee payment through
the integrated payment service, and
the system records successful and
failed transaction outcomes.
IR-04ADOtoDEVx shall
support integration
## dependencies needed
to store, retrieve, or
share digital
prescriptions when
external prescription
storage, document
management, or
related services are
used.
HighFR-13, [S3]Doctors can upload and maintain
digital prescriptions, and the system
can persist and retrieve prescription
records through the configured
integration path where applicable.
## 7. Business Rules
The business rules for this appointment management capability are derived from the stated
actions and role-based responsibilities described in the source material. They define what
each user group must be able to do and the conditions under which appointment-related
activities occur. The rules are limited to explicitly supported scope, including appointment
lifecycle actions, doctor availability, schedule management, and administrative oversight.
Where the source does not specify operational detail such as approval steps, exception
paths, or data validation thresholds, those details are noted as not specified in source.
IDRuleRationale
BR-01Patients must be able to book
appointments with doctors
based on doctor availability.
## [S1][S4]
The source explicitly states
that patients can book
appointments with doctors
based on their availability. [S1]
## [S4]
BR-02Patients must be able to
reschedule existing
appointments with doctors
based on doctor availability.
## [S1][S4]
The source explicitly includes
rescheduling appointments
and ties appointment actions
to doctor availability. [S1][S4]
BR-03Patients must be able to
cancel existing appointments.
## [S1][S4]
The source explicitly states
that patients should be able to
cancel appointments. [S1][S4]
## ASTRA

IDRuleRationale
BR-04Doctor availability must be
presented through available
time slots for patient viewing
and appointment selection.
## [S1][S4]
The source states that
patients should be able to
view available time slots and
book based on doctor
availability, implying that
availability must be
represented through
selectable slots. [S1][S4]
BR-05Patients must be able to view
doctor profiles before or
during appointment selection.
## [S1][S4]
The source explicitly requires
patients to view doctor
profiles. [S1][S4]
BR-06Patients must be able to view
appointment details for their
appointments. [S1][S4]
The source explicitly requires
visibility of appointment
details. [S1][S4]
BR-07The system must provide
booking confirmations to
patients for appointment
bookings. [S1][S4]
The source explicitly states
that patients should be able to
view booking confirmations.
## [S1][S4]
BR-08Doctors must be able to
manage their schedules in the
system. [S1][S4]
The source explicitly states
that doctors should be able to
manage their schedules. [S1]
## [S4]
BR-09Doctors must be able to
access patient appointment
information relevant to their
appointments. [S1][S4]
The source explicitly states
that doctors should be able to
access patient appointment
information. [S1][S4]
BR-10Administrators must be able to
monitor appointments across
the hospital. [S1][S4]
The source explicitly states
that administrators should be
able to monitor appointments
across the hospital. [S1][S4]
BR-11Administrators must be able to
manage appointments across
the hospital. [S1][S4]
The source explicitly states
that administrators should be
able to manage appointments
across the hospital. [S1][S4]
BR-12Access to appointment-related
functions must be role-based,
with patients, doctors, and
administrators each
performing only the
responsibilities identified for
their role. [S1][S2][S3][S4]
The source defines distinct
target users and separate
responsibilities for patients,
doctors, and administrators,
implying role-based access
boundaries. [S1][S2][S3][S4]
BR-13Approval conditions, exception
handling procedures, fallback
behavior, and detailed data
completeness validations are
not specified in source.
Not specified in source.
## ASTRA

## 8. Data Requirements
The data requirements are based on the business objects explicitly referenced in the
appointment management scope and accepted functional requirements. These include user-
facing and operational records needed to support appointment booking, schedule
management, profile viewing, administrative oversight, patient medical history access,
digital prescription management, online consultation fee payments, and hospital admission/
discharge record management. Only entities clearly supported by the source have been
included. Where source-system origins or additional structural detail are not stated, they are
marked as not specified in source.
The system shall support data entities and records for: patient medical history, including
previous diagnoses and treatments, with access limited to the patient’s own authorized
records; digital prescriptions uploaded and maintained by doctors; payment transaction
records for online consultation fee payments, including status and audit-relevant details
where applicable; and patient admission and discharge records managed by hospital staff.
These data requirements support FR-12 [S2], FR-13 [S3], FR-14 [S2] [S5], and FR-15 [S4].
8.1 Data Entities
EntityKey AttributesRelationshipsSource Notes
PatientPatient identifier;
role/type as
patient;
appointment
information
reference [S1]
## [S3][S4]
A patient can
book,
reschedule, and
cancel
appointments; a
patient is
associated with
appointment
details and
booking
confirmations.
## [S1][S4]
Not specified in
source
Patient is
explicitly
identified as a
user/stakeholder
in the
appointment
workflow. [S1]
## [S2][S3]
DoctorDoctor identifier;
profile
information;
availability;
schedule [S1]
## [S4]
A doctor has a
profile, available
time slots, a
schedule, and
associated
patient
appointments.
## [S1][S4]
Not specified in
source
Doctor profiles
and schedules
are explicitly
referenced. [S1]
## [S4]
AdministratorAdministrator
identifier; role/
type as
administrator
## [S1][S3][S4]
An administrator
monitors and
manages
appointments
across the
hospital. [S1][S4]
Not specified in
source
Administrator is
explicitly
identified as a
user/stakeholder
with hospital-
wide
appointment
oversight. [S1]
## [S2][S3][S4]
## ASTRA

EntityKey AttributesRelationshipsSource Notes
AppointmentAppointment
identifier;
appointment
details; status
implied by
booking,
reschedule, and
cancellation
actions [S1][S4]
An appointment
links a patient
with a doctor
and is subject to
booking,
rescheduling,
cancellation,
monitoring, and
management.
## [S1][S4]
Not specified in
source
Appointment is
the central
business object
in the described
workflow. [S1]
## [S4]
Doctor ProfileProfile
information [S1]
## [S4]
A doctor profile
is associated
with a doctor
and is viewable
by patients. [S1]
## [S4]
Not specified in
source
Explicitly
mentioned as
viewable
information. [S1]
## [S4]
Available Time
Slot
Time slot;
availability
status [S1][S4]
Available time
slots are
associated with
a doctor and
used for
appointment
booking and
rescheduling.
## [S1][S4]
Not specified in
source
Explicitly
referenced as
viewable by
patients and tied
to doctor
availability. [S1]
## [S4]
ScheduleSchedule
details;
availability
information [S1]
## [S4]
A schedule is
associated with
a doctor and
influences
available time
slots and
appointments.
## [S1][S4]
Not specified in
source
Doctors are
explicitly
required to
manage their
schedules. [S1]
## [S4]
Booking
Confirmation
Confirmation
details [S1][S4]
A booking
confirmation is
associated with
an appointment
and is viewable
by the patient.
## [S1][S4]
Not specified in
source
Explicitly
mentioned as
information
patients should
be able to view.
## [S1][S4]
Hospital
Appointment
View
Hospital-wide
appointment
information [S1]
## [S4]
Supports
administrators
monitoring and
managing
appointments
across the
hospital. [S1][S4]
Not specified in
source
Included
because the
source explicitly
requires hospital-
wide
administrative
monitoring and
management of
appointments.
## [S1][S4]
## ASTRA

8.2 Data Migration / Data Setup
The source material describes functional scope for appointment management but does not
define legacy data conversion or migration expectations. As a result, migration requirements
can only be stated at a high level where directly supported by the domain objects named in
## scope. Detailed migration strategy, sequencing, validation, ownership, and cutover
## constraints are not specified in source.
- Appointment data migration requirements are not specified in source.
- Doctor profile data migration requirements are not specified in source.
- Doctor schedule and available time slot migration requirements are not specified in
source.
- Patient data migration requirements are not specified in source.
- Booking confirmation history migration requirements are not specified in source.
- Source systems, migration approach, reconciliation rules, and cutover plan are not
specified in source.
## 9. Constraints, Assumptions, and Dependencies
9.1 Constraints
Constraint IDConstraintSource / Traceability
C-01The solution scope is limited
to the appointment-related
capabilities explicitly
described in the source.
## [S1][S4]
C-02Appointment booking and
rescheduling must be based
on doctor availability.
## [S1][S4]
C-03The identified user groups are
limited to patients, doctors,
and administrators.
## [S2][S3]
9.2 Assumptions
Assumption IDAssumptionSource / Traceability
A-01Doctors have availability
information that can be used
by the system for booking and
rescheduling.
## [S1][S4]
A-02Appointment information
exists in a form that can be
viewed by patients, doctors,
and administrators according
to their stated interactions.
## [S1][S4]
A-03The hospital uses
administrators to oversee
appointments across the
hospital.
## [S1][S4]
## ASTRA

9.3 Dependencies
Dependency IDDependencySource / Traceability
D-01Patient booking and
rescheduling depend on
doctor availability being
maintained in the system.
## [S1][S4]
D-02Patient ability to view available
time slots depends on doctor
schedule information being
available.
## [S1][S4]
D-03Doctor access to patient
appointment information
depends on appointment
records being maintained in
the system.
## [S1][S4]
D-04Administrative monitoring and
management depend on
hospital-wide appointment
information being available in
the system.
## [S1][S4]
## 10. Risks and Mitigations
Risk IDRiskImpactLikelihood /
Severity
MitigationSource /
Traceability
RISK-01Requirement
gaps due to
limited
source detail
may lead to
incomplete or
ambiguous re
quirements,
especially for
non-
functional,
data,
integration,
and
governance
specifics.
May delay
analysis,
validation,
design, and
downstream
delivery
decisions.
Likelihood:
High /
Severity:
Medium
Validate
detailed requi
rements,
business
rules, data re
quirements,
and
integration
needs with
## stakeholders
in
subsequent
elicitation
and review
cycles.
## [S1][S4]
## ASTRA

Risk IDRiskImpactLikelihood /
Severity
MitigationSource /
Traceability
RISK-02If doctor
availability is
not
accurately
maintained,
patients may
be unable to
book or
reschedule
appropriately.
May cause
scheduling
conflicts or
failed
appointment
management
actions.
Likelihood:
Medium /
Severity: High
Ensure
doctor
schedule
management
and
availability
handling are
defined and
validated as
part of
detailed
## requirements
and solution
design.
## [S1][S4]
RISK-03If role
boundaries
are not
clearly
implemented,
users may
not receive
the functions
needed for
their responsi
bilities.
May reduce
usability and
operational
effectiveness
for patients,
doctors, or ad
ministrators.
Likelihood:
Medium /
Severity:
Medium
Confirm role-
based
capability
mapping for
patients,
doctors, and
administrators
during
## requirements
validation
and design
review.
## [S1][S2][S3]
## [S4]
## 11. Timeline and Milestones
Milestone /
## Timeline Item
DescriptionDate / SequenceSource /
Traceability
Project timelineNot specified in
source.
Not specified in
source
Not specified in
source
Delivery phasesNot specified in
source.
Not specified in
source
Not specified in
source
MilestonesNot specified in
source.
Not specified in
source
Not specified in
source
Release notes or
sequencing
Not specified in
source.
Not specified in
source
Not specified in
source
## 12. References and Traceability
## ASTRA

Citation IDSourceTypeNotes
[S1]projectDescriptionproject_inputThe healthcare
system should allow
patients to book,
reschedule, and
cancel appointments
with doctors based on
their availability.
Patients should be
able to view doctor
profiles, available
time slots,
appointment det...
[S2]targetAudienceproject_inputPatients, doctors,
administrators
[S3]stakeholdersproject_inputPatients, doctors,
administrators
[S4]keyFeaturesproject_inputBook, reschedule,
and cancel
appointments; view
doctor profiles,
available time slots,
appointment details,
and booking
confirmations; doctors
manage schedules
and access patient
appointment
information;
administrator...
[S5]existingRequirementsexisting_requirements## Project Name
ADOtoDEVx ##
Project Description
The healthcare
system should allow
patients to book,
reschedule, and
cancel appointments
with doctors based on
their availability.
Patients should be
able to view docto...
Requirement Traceability Map
## ASTRA

Requirement IDRequirement SummarySource Document /
Source Section
FR-01The system shall allow
patients to book appointments
with doctors based on doctor
availability.
## [S1] [S4]
FR-02The system shall allow
patients to reschedule existing
appointments with doctors
based on doctor availability.
## [S1] [S4]
FR-03The system shall allow
patients to cancel existing
appointments.
## [S1] [S4]
FR-04The system shall allow
patients to view doctor profiles.
## [S1] [S4]
FR-05The system shall allow
patients to view available
doctor time slots.
## [S1] [S4]
FR-06The system shall allow
patients to view appointment
details.
## [S1] [S4]
FR-07The system shall allow
patients to view booking
confirmations.
## [S1] [S4]
FR-08The system shall allow
doctors to manage their
schedules.
## [S1] [S4]
FR-09The system shall allow
doctors to access patient
appointment information.
## [S1] [S4]
FR-10The system shall allow
administrators to monitor
appointments across the
hospital.
## [S1] [S4]
FR-11The system shall allow
administrators to manage
appointments across the
hospital.
## [S1] [S4]
NFR-01The system shall enforce role-
appropriate access by
supporting distinct usage for
patients, doctors, and
administrators according to
the functions described in the
source.
## [S1] [S2] [S3] [S4]
## ASTRA

Requirement IDRequirement SummarySource Document /
Source Section
NFR-02The system shall maintain
appointment availability
consistency so that booking
and rescheduling actions are
based on current doctor
availability.
## [S1] [S4]
NFR-03The system shall provide
confirmation visibility for
completed booking actions.
## [S1] [S4]
TR-01The solution shall operate as
a healthcare system that
supports appointment
management for patients,
doctors, and administrators.
## [S1] [S2] [S3] [S4]
TR-02The system shall maintain
doctor availability data in a
manner that supports booking,
rescheduling, schedule
management, and
appointment oversight
functions.
## [S1] [S4]
TR-03The system shall maintain
appointment records in a
manner that supports viewing
appointment details, booking
confirmations, doctor access,
and administrator oversight.
## [S1] [S4]
IR-01ADOtoDEVx shall support the
source-described system-to-
system connectivity,
authentication exchange, data
exchange, synchronization,
and external service
interactions.
## [S1]
## 13. Approval Matrix
Approver /
Reviewer
RoleResponsibil
ity
Approval
Status
Sign-off
Details
Source /
Traceability
PatientsStakeholder
group
Review
patient-facing
appointment
capabilities
as applicable.
Not specified
in source
Not specified
in source
## [S2][S3]
## ASTRA

Approver /
Reviewer
RoleResponsibil
ity
Approval
Status
Sign-off
Details
Source /
Traceability
DoctorsStakeholder
group
Review
doctor
schedule and
appointment
information
capabilities
as applicable.
Not specified
in source
Not specified
in source
## [S2][S3]
Administrator
s
Stakeholder
group
Review admin
istrative
monitoring
and
management
capabilities
as applicable.
Not specified
in source
Not specified
in source
## [S2][S3]
Approval
authority
Not specified
in source
Not specified
in source
Not specified
in source
Not specified
in source
Not specified
in source
## 14. Additional Organizational Guidelines
Guideline AreaGuidanceSource / Traceability
Organizational guidelinesTBDTBD
Citation Catalog
Citation IDSourceTypeNotes
[S1]projectDescriptionproject_inputThe healthcare
system should allow
patients to book,
reschedule, and
cancel appointments
with doctors based on
their availability.
Patients should be
able to view doctor
profiles, available
time slots,
appointment det...
[S2]targetAudienceproject_inputPatients, doctors,
administrators
[S3]stakeholdersproject_inputPatients, doctors,
administrators
## ASTRA

Citation IDSourceTypeNotes
[S4]keyFeaturesproject_inputBook, reschedule,
and cancel
appointments; view
doctor profiles,
available time slots,
appointment details,
and booking
confirmations; doctors
manage schedules
and access patient
appointment
information;
administrator...
[S5]existingRequirementsexisting_requirements## Project Name
ADOtoDEVx ##
Project Description
The healthcare
system should allow
patients to book,
reschedule, and
cancel appointments
with doctors based on
their availability.
Patients should be
able to view docto...
Open Questions, Gap Analysis, and Recommendations
Item TypeDescriptionSource / Traceability
Open QuestionWhat integrations, if any, are
required with existing hospital
or clinical systems?
Not specified in source
Open QuestionWhat specific fields must be
included in doctor profiles,
appointment details, and
booking confirmations?
## [S1][S4]
Open QuestionWhat schedule management
actions are required for
doctors beyond general
schedule management?
## [S1][S4]
Open QuestionWhat specific appointment
management actions are
permitted for administrators?
## [S1][S4]
Open QuestionAre there any explicit security,
privacy, compliance, retention,
audit, or performance
## requirements?
Not specified in source
## ASTRA

Item TypeDescriptionSource / Traceability
Gap AnalysisThe source provides clear
high-level functional scope but
limited detail for non-
functional, data, integration,
and operational governance
## requirements.
## [S1][S4]
RecommendationConduct stakeholder
validation sessions with
patients, doctors, and
administrators to refine
detailed workflows, role
permissions, and acceptance
expectations.
## [S1][S2][S3][S4]
RecommendationComplete Pass 2 for business
rules and data requirements
before baselining final
## requirements.
## [S1][S4]
Gap Analysis and Recommendations
CategoryStatusFindingRecommendation
## Stakeholders and
personas
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
Rules, validations,
## constraints,
## assumptions,
## dependencies
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
Data requirementsnot_applicableNo clear source
signal was found for
this checklist category.
No action required.
Integrations and APIsnot_applicableNo clear source
signal was found for
this checklist category.
No action required.
Workflow and processnot_applicableNo clear source
signal was found for
this checklist category.
No action required.
Reporting, analytics,
dashboard, audit
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
Notifications and
communications
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
## ASTRA

CategoryStatusFindingRecommendation
Compliance, privacy,
governance,
regulatory
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
Acceptance criterianot_applicableNo clear source
signal was found for
this checklist category.
No action required.
Traceabilitynot_applicableNo clear source
signal was found for
this checklist category.
No action required.
Gaps, ambiguity,
conflicts, open
questions
not_applicableNo clear source
signal was found for
this checklist category.
No action required.
## ASTRA