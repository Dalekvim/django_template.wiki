This is all pritty-much copied and pasted from --> [this](https://simpleisbetterthancomplex.com/tips/2016/09/06/django-tip-14-messages-framework.html) <--
# Creating a Message
```
messages.<message_type>(request, <message_goes_here>)
```
Message types Include:
- info
- success
- warning

# Displaying messages in "base.html"
I've altered it slightly from the website so that it uses Bootstrap.
```
{% if messages %}
  <ul class="messages">
    {% for message in messages %}
      <li class="alert alert-{{ message.tags }}" role="alert">{{ message }}</li>
    {% endfor %}
  </ul>
{% endif %}
```