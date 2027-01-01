[![MIXTRIO Group · IT infrastructure, software, telecoms, AI and automation · France, since 2000](https://raw.githubusercontent.com/mixtrio-group/.github/main/profile/assets/mixtrio.png)](https://mixtrio.net/)

[Website](https://mixtrio.net/) · [Our story](https://mixtrio.net/a-propos-de-mixtrio/) · [LinkedIn](https://www.linkedin.com/company/mixtrio/) · [Contact us](https://mixtrio.net/contactez-nous/)

**MIXTRIO is a technology group based in western France.** In 1995, Raphaël Deret and Frédéric Larible worked together on a school intranet. In 2000, they co-founded MIXTRIO to build and host websites. Today, our teams run IT infrastructure, develop business applications and connect people through business telephony.

## Our three companies

[![Xithi, Pure Mans Web and Senetel](https://raw.githubusercontent.com/mixtrio-group/.github/main/profile/assets/companies.png)](https://mixtrio.net/nos-filiales/)

| Company | What we do |
| --- | --- |
| **[Xithi](https://xithi.net/)** · [GitHub](https://github.com/xithi-fr) | Manage IT systems, host servers and cloud infrastructure, monitor services and support users. |
| **[Pure Mans Web](https://puremansweb.fr/)** · [GitHub](https://github.com/PureMansWeb) | Build and maintain business applications, connect e-commerce platforms to existing software and operate web servers. |
| **[Senetel](https://senetel.fr/)** | Design and install IP phone systems, connect contact centres and provide fibre and internet access. |

## Automation and AI

As an **official n8n partner**, we build integrations for teams that depend on their workflows every day. One recurring challenge is preserving saved workflow settings when an API changes. Another is making data from different systems consistent before it reaches the next application.

### [Format Template for n8n](https://github.com/rldet9/FormatTemplate)

Our MIT-licensed community node normalises names, phone numbers, country codes and French postal addresses. Here is what one step can do to a contact record.

| Field | Input | Output |
| --- | --- | --- |
| Name | `jean-pierre DUPONT` | `Jean-Pierre Dupont` |
| Phone | `+33 3 20 00 00 00` | `03 20 00 00 00` |
| Country | `Royaume-Uni` | `GB` |

These three transformations work offline. French address verification uses an external geocoding service.

[Explore the code](https://github.com/rldet9/FormatTemplate) · [Try the example workflows](https://github.com/rldet9/FormatTemplate/tree/main/examples) · [Report an issue](https://github.com/rldet9/FormatTemplate/issues)

### In development

- **OpenAPI tooling for n8n** — Generate nodes from API specifications and detect changes that could break saved workflows.
- **Open WebUI extensions** — Turn timestamped transcripts into readable conversations, organise chats and help users understand the impact of large attachments.

## Contributing

Found an edge case? Open an issue in the relevant repository with the software version, a minimal example and the result you expected. Please use synthetic data and remove credentials, private URLs and personal information.
