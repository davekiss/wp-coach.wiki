# Coach - Ideas / Features

> “Coach transforms your website into a training epicenter.”

The basic product is an open source learning management system with video content integration, implemented as a plugin for WordPress.

Once the plugin is installed on a WordPress website, it should provide functionality to cover administration, documentation, tracking, reporting and delivery of training courses to learners through the website.

As such, the core functionality will include:

## Administrative functions:
- Help / Guide page to explain how to get started and use the plugin
- Settings for Coach itself;
  - Currency settings
  - Anonymous Usage Tracking settings
  - License(s) for plugin itself, addons / unlocked functionality etc.
- Creation / Editing / Deletion of Courses;
  - Courses need basic info such as:
    - Title
    - Description
    - Topics / Tags
    - Prerequisite knowledge / courses
    - (Optional) Price (user can elect to sell course)
  - They also need to be divided up into sections, so each course needs;
    - Section Creation / Editing / Deletion
    - Information about each section(?), such as estimated length (time), number of lessons within (presumably programmatically), Difficulty
  - Prerequisite sections
  - Ordering of lessons in a section
  - Linking between lessons and sections
- Creation / Editing / Deletion of Lessons, with data such as;
  - WordPress post content, e.g. formatted text data, shortcodes etc.
  - Video content, served through Vimeo integration or self hosted (?)
    - Additional video management tools / options if self-hosted

## Learner functions:
- Basic user registration / confirmation (basically provided by WP) 
- Custom user profile fields,ideally captured on registration;
  - Personal goals / Learning objectives
  - Interested topics / tags
  - Preferred learning methods / mediums
- Course search
- List / display of suggested courses for user
- Course page
  - Shows all basic information
  - Number of other learners enrolled / already graduated (?)
  - Previews / snippets of lessons
  - Strong call to action to enroll, perhaps with mention of which of the users’ objectives will be achieved or progressed towards through this course
  - Once enrolled, course page shows actual content rather than just previews
- Course enrolment
  - Optionally including payment processing to pay for course
- Lesson viewer, either as part of course page once enrolled with easy automatic progression between lessons, or more structured with lessons on their own pages. 
  - Udemy has a great example of an automated lesson viewer 
- Graduation page once all lessons are complete, with award gained and suggestions of courses to proceed onto next, or perhaps even career options / affiliate links to jobs sites
- Custom user profile page displaying custom fields and additional information such as;
  - Enrolled courses, with progress
  - Courses completed
  - Awards / certificates gained, with public link to show off user profile with awards

## Commercialization
- Themes
  - Basic theme with solid integration for sale
- Extensions
  - API key(s) for e.g. Vimeo
  - Payment Gateways (ship with PayPal Express, sell Stripe and PayPal Pro)
  - Quizzes
  - Course Subscriptions
  - Certification(s) awarded (Badges)
  - Possibly integration with providers of other content formats, e.g. Prezi