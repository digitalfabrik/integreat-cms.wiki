**Admin**: Admin user for one instance. The admin can create new users for this instance and access/edit all content in it.

**Dashboard**: starting page for CMS users.

**Entity (or Model)**: A single instance of page, location, event, etc.

**Event**: A set of location, time, and description

**Extras**: Are additional content for the front end (apps), which is activated with settings in the CMS.

**Page**: A page that contains text about a specific topic and is displayed on a UI to end-users. Pages can have translations into other languages.

**Page-Meta**: Meta information about a page, like ID, permalinks, available languages, parents, children.

**POI (Point of Interest)**: A set of coordinates, title, and further details.

**Notification**: A short message with important updates for end users. It can be sent with Firebase Cloud Messaging and is additionally available on an API endpoint.

**Region**: Each site (city, county, instance) has its own content (previously _blog_). Users are granted access to one or more instances. One instance has at least one _admin_ (previously _Verwalter_).

**Slug**: Unique identifier of a page that is also the last part of the URL path.

**Superadmin**: users that have access to the Django backend and can access and change all data.

**URL-schema**: api.integreat.app/[city]/[language]/[slug], cms.integreat.app.de/[city]/[language]/, web.integreat.app/[city]/[language]/[slug]