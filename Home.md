# 1. Introduction
This is the arc42 documentation for the Compass project, extended with a chapter about the internal organization `02 Internal Organization`. Compass is a time, mood and incident tracking system for the organization `Stadtmuur`.

# 2. Business Context
`Stadtmuur` is an organization dedicated to supporting young individuals (in the following document named as participants) in their integration into the workforce, offering services such as job training and re-entry programs. Amongst their re-entry programs is a catering service which contributes to the community by providing a welcoming atmosphere and delicious, high-quality meals. For more details, you can visit their website at [stadtmuur.ch](https://stadtmuur.ch/).

# 3. Technical Context
Compass must be accessible via browser and must be mobile enabled. Either on-premises or a cloud solutions are possible options. The technology stack has to contains only open-source technologies to avoid costs while increasing flexibility. Compass does not have to be integrated into an existing environment.

Privacy is a critical concern. Therefore, the system will operate without any external services for processing or storing data. All critical functions require strict access controls to ensure data privacy. The architecture is designed for easy maintenance, using well-documented, widely-adopted open-source solutions with straightforward updates and troubleshooting.

# 4. Quality Goals
Our goal is to develop a web application for the “Stadtmuur” organization, which allows the participants to record their working hours. Additionally, the application provides functionalities for daily reports and mood feedback by both the social workers and the participants. We aim to provide a simple supporting tool for the social workers to document the work time of the participants, give feedback on their daily experience, and track critical events. 

With regard to ISO 25010 this leads us to the following potential topics of interest:
- Security
- Maintainability 
- Performance Efficiency
- Compatibility

# 5. Requirements
Based on these goals we can conclude the following requirements:
1. Time Tracking: Participants can log their daily working hours, including start, end times, and breaks. Social workers confirm the time tracking of the participants.
2. Daily Reports: An option for social workers to write a brief report on daily activities and notable occurrences.
3. Mood Tracking: Participants and social workers can categorize the mood of the participant at the end of the day according to several predefined categories.
4. Exceptional incident tracking: Social worker can report the occurrence of special events of the participants.
5. Data Visualization: Display of collected data in forms of charts and reports to identify trends and patterns, consolidating the daily report, working time, mood and incident tracking.
6. User Management: Authentication and authorization of users to protect access to personal and sensitive data. At least two roles: Participants and social worker

# 6. Stakeholder
The main stakholders are the following:
1. Social Worker (end-users):
Wants an easy way to enter their time and mood.
2. Participant (end-users):
Wants a simple supporting tool to document the work time of the participant and gain insight into the occurence of critical events.
3. Administrator (end-user):
Wants an easy way to maintain the app.
4. Stadtmuur (client):
Wants a simple and affordable app.