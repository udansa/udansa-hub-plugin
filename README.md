# udansa Hub for AI assistants

Run your dance school or your events from Claude, ChatGPT or Gemini: plan courses, set up events with ticket phases, look after locations, rooms, teachers, products, promo codes and your public profile, and find gaps in your listings. The assistant works on the data of your own business in [udansa Hub](https://udansa-hub.com/en/).

## What you need

An account in udansa Hub and the right to change its settings (owners and management). The connection is part of every plan.

## Install

**Claude**: add the udansa Hub connector from the directory. In Claude Code:

```
/plugin marketplace add udansa/udansa-hub-plugin
/plugin install udansa-hub@udansa
```

**ChatGPT**: open the plugin directory and add udansa Hub.

**Gemini CLI**:

```
gemini extensions install https://github.com/udansa/udansa-hub-plugin
```

**Any other MCP client**: add `https://mcp.udansa-hub.com/mcp` as a remote server.

On first use the sign-in of udansa Hub opens. There you see which app asks, and you choose what it may read, change or delete. What the app asks for is already ticked, deleting included; "Everything except deleting" takes the delete rights away and ticks all others.

## Try this

- Which courses do I run at the moment, and which still have free places?
- Plan a salsa beginners course, Tuesdays 19:30 to 20:30, eight weeks from March, in our big hall.
- Check my courses and events for missing descriptions, prices and pictures.
- How do I refund a ticket in udansa Hub?

## Skills

Your assistant loads these instructions by itself when a task fits. Where Claude supports skills from connectors, it also gets them from the connector alone, without this plugin.

| Skill | For |
| --- | --- |
| `get-started` | The first look at your business and useful first tasks |
| `plan-courses-and-events` | Courses, workshops, parties and festivals with rooms, teachers and ticket phases |
| `plan-a-festival` | The programme of a festival with many workshops, rooms and bookable places |
| `manage-class-dates` | Cancelling, moving and adding single dates of a course |
| `check-my-listings` | Finding gaps and outdated entries, and fixing them |
| `read-utilisation` | How full courses and events are, and what to do first |
| `products-and-promo-codes` | Shop products, stock and discount codes |
| `improve-public-profile` | Texts, pictures and links of your public page |

## What it does with your data

The plugin holds no code that runs on your computer and stores nothing. It connects your assistant to one server, `https://mcp.udansa-hub.com/mcp`, operated by udansa GmbH. The server receives the tool calls your assistant makes, including the texts you want to save, and answers with courses and their single sessions, events, locations, rooms, teachers, livestreams, products, promo codes and the profile of your business (texts, pictures, name, address and contact details). That includes contact details of your teachers when you allow that area. It never hands out bookings, customers, payments or invoices.

When your assistant looks up how something works, the server passes the question and its language to the search of udansa-hub.com, without your IP address or anything about your account. The question is not stored.

The provider of your assistant processes what you type and what the tools answer, under its own terms. You can end the connection at any time in udansa Hub under Settings, Integrations, API keys.

[Privacy policy](https://udansa-hub.com/en/privacy/) · [Terms](https://udansa-hub.com/en/terms/) · [Documentation](https://udansa-hub.com/en/docs/ai/mcp-server/)

## Help

support@udansa.com

This repository is generated from the udansa Hub source; please report problems by e-mail or as an issue here.

## License

MIT for the skills, manifests and this text. The name and the logo of udansa are not part of the license, see [NOTICE](NOTICE).
