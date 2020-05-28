Members and organizations are displayed with so-called _cards_. This element takes an `info` parameter and can be included in any markdown element via

```
{% include card.html info=info %}
```

To create a card for the de-RSE organization, you would, for instance, write

```
{% include card.html info=site.data.committee.national_chapters.deRSE %}
```

The source template is defined by the file [_includes/card.html](../blob/master/_includes/card.html), and defines

1. A header (`info.name`)
2. An image (`info.avatar`)
3. Some auxiliary information (`info.long_name`, `info.affiliation`, `info.location`)
4. Social media buttons (`info.website`, `info.email`, `info.twitter`, `info.internal`, `info.github`)
5. Teams badges (one badge per team in `info.teams`)

The example above renders like

<img src="https://user-images.githubusercontent.com/9960249/83205121-031d6300-a14e-11ea-873b-f3529e052848.png" width="265px" />

Everything but the header is optional.