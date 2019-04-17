# Multiple Regions

## Views
To get the current region/site in a view, call the following method with the current request as parameter:
```
current_region = Site.get_current_site(request)
```

## Templates
To retrieve the current region/site within a template, use the variable `site`.
```
{% if site %}
    {{ site.name }}
{% else %}
    {% trans 'Network Management' %}
{% endif %}
```
This is possible, because the custom context processor `site_slug_processor` injects this variable to every template.
Have a look at `/backend/backend/context_processors.py` for further information.
