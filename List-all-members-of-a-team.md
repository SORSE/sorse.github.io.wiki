You can include the [team-members.html](../blob/master/_includes/team-members.html) template to list all members of a specific team. If you want to list all members of the Organizational committee (`orga`, see [committees.yml](../blob/master/_data/committee/committees.yml)), for instance, you can include the following snippet in your markdown document

```
{% include team-members.html team="orga" %}
```

You can combine this with a loop over the different categories. For instance, if you want to create one section per committee, make a loop over the keys in [committees.yml](../blob/master/_data/committee/committees.yml), and use the include here. The code for this looks like

```
{% for item in site.data.committee.committees %}
{% assign org = item[0] %}
{% assign info = item[1] %}
<h3 id="{{ org }}">{{ info.name }}</h3>
{% include team-members.html team=org %}

{% endfor %}
```
Note that we use the `<h3>` tag here in order to assign the `id` property to the committee identifier. This makes the headline independent of the ``info.name``.