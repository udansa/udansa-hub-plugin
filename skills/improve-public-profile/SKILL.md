---
name: improve-public-profile
description: Use when the user wants to write or improve the public page of their dance business on udansa, including the description, links, languages, logo, cover picture and gallery.
---

# Improve the public profile

The profile is what dancers see on udansa.com before they book. Changes are public at once.

## Look first

1. Read `udansa_profile_get`. Read a page of `udansa_courses_list` and `udansa_events_list` too, if these are listed: they show what the business really offers.
2. Say in a few lines what is good and what is missing: `description`, `logo_url`, `cover_image_url`, `gallery_images`, `website`, `phone`, social profiles, `default_spoken_languages`.

## Write the description

- Start with what is danced, for whom and where. Then what makes the place special, then how a newcomer starts.
- Use only facts from the profile, the courses and the user. No invented awards, reviews, numbers of members or years.
- Short paragraphs, no list of keywords, no capitals for effect. Write in the language of the existing text.
- Offer one version. Show old and new side by side and save with `udansa_profile_update` after the user agrees.

## Pictures and links

- Pictures are public addresses of JPG, PNG, WebP or GIF files. udansa stores its own copies. Use only pictures the user names and may use.
- The field `cover_image_url` of `udansa_profile_update` says which ratio and size the cover needs.
- A write to `gallery_images` replaces all pictures. To add one, send back the ones that are there and add the new one. Give each an `alt_text` that says what it shows.
- Do not guess the address of a social profile. Ask for it.

## Not possible here

Name, e-mail and address of the business can be read, not changed. The user changes them in the hub.
