---
layout: page
title: Contact
description: "Send a question, a correction or a guide suggestion."
permalink: /contact/
---

<p>Have a question about an essay, spotted something that needs correcting, or want to suggest a topic? Use the form below. Messages are read personally, though a reply can take a few days.</p>

{% if site.contact_form_endpoint and site.contact_form_endpoint != "" %}
<form action="{{ site.contact_form_endpoint }}" method="POST" class="luxe-form">
  <input type="hidden" name="_subject" value="New message from Luxe Cultura">
  <input type="hidden" name="_next" value="{{ '/thanks/' | absolute_url }}">
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">

  <label for="contact-name">Name</label>
  <input type="text" id="contact-name" name="name" autocomplete="name" required>

  <label for="contact-email">Email</label>
  <input type="email" id="contact-email" name="email" autocomplete="email" required>
  <p><small>Used only to reply to you. It is not added to a mailing list.</small></p>

  <label for="contact-message">Message</label>
  <textarea id="contact-message" name="message" rows="7" required></textarea>

  <button type="submit" class="btn">Send message</button>
</form>
{% else %}
<div class="alert" role="status">
  <strong>The contact form is being set up.</strong> It will be available here shortly. Thank you for your patience.
</div>
{% endif %}
