# Care Fund end-to-end tests

Maestro flows that open [https://carefund.ke](https://carefund.ke) in Chromium and walk the public site: homepage, hero donate card, story video, campaigns, about, and one anonymous M-Pesa donation that checks the receipt email.

Every flow is tagged `Web`. The site address is set at the top of each file.

## What you need

- **Java 17 or newer.** Check with `java -version`. If Maestro cannot find Java, set `JAVA_HOME` to your JDK folder (for example `C:\Program Files\Java\jdk-27`).
- **Maestro CLI.** These flows were written for Maestro 2.x.
- **A desktop window.** A few steps depend on layout. The video flow closes the player by tapping near the top-right of the page, so run in a normal desktop browser rather than a phone-sized window.
- **Internet access.** The flows hit the live site.

The donation flow also needs a Maildrop mailbox and a phone that can approve a real M-Pesa prompt. Details are in [Anonymous donation](#anonymous-donation).

## Install Maestro

In Git Bash:

```bash
curl -Ls "https://get.maestro.mobile.dev" | bash
```

Add the Maestro `bin` folder to your `PATH`. On a typical Windows install that folder is:

```bash
export PATH="$PATH:$HOME/.maestro/maestro/bin"
```

In PowerShell, for the current session:

```powershell
$env:Path += ";$env:USERPROFILE\.maestro\maestro\bin"
```

Confirm the CLI is available:

```bash
maestro -v
```

A warning about a final field being mutated by picocli is safe to ignore on newer JDKs.

## Run the tests

From this folder.

Check that the YAML parses:

```bash
maestro check-syntax .
```

Run one flow:

```bash
maestro test 1-home.yaml
```

Run every flow except the live donation:

```bash
maestro test \
  1-home.yaml \
  1.1_hero.yaml \
  1.2_video.yaml \
  1.3_explore_campaigns.yaml \
  1.4_impacts.yaml \
  1.5_fundraising_section.yaml \
  2_about.yaml \
  3_campaign_list.yaml \
  3.1_campaign_detail.yaml
```

Run every flow in the folder, including the donation (only after the [donation variables](#anonymous-donation) are set):

```bash
maestro test --include-tags Web .
```

Each flow taps **Decline** on the cookie banner when that banner is showing, then continues.

### Headless and reports

Headless mode does not open a visible browser. Pass a desktop size so point taps still land in the right place:

```bash
maestro test --headless --screen-size 1440x900 1-home.yaml
```

Write an HTML or JUnit report:

```bash
maestro test --format HTML --output report.html 1-home.yaml
maestro test --format JUNIT --output report.xml 1-home.yaml
```

Screenshots, logs, and command traces for a run are written under `~/.maestro/tests` unless you pass `--debug-output` or `--test-output-dir`.

## Flows

| File | What it checks |
| --- | --- |
| `1-home.yaml` | Homepage loads, main sections render, images finish loading, header links and search work |
| `1.1_hero.yaml` | Hero copy and colours, KES amount ladder, custom amount rules, Donate Now and Explore Campaigns |
| `1.2_video.yaml` | Story block, play and close, share sheet and copy link |
| `1.3_explore_campaigns.yaml` | Campaign cards on the homepage and the campaigns page |
| `1.4_impacts.yaml` | Impact figures: campaigns, funds raised, partners, donors |
| `1.5_fundraising_section.yaml` | Fundraising copy and the fundraise block |
| `2_about.yaml` | About page: mission, vision, values, how it works |
| `3_campaign_list.yaml` | Campaigns list and the Care Fund organisation block |
| `3.1_campaign_detail.yaml` | Search, campaign page, share link, donate entry |
| `4_anonymous_donation_and_receipt.yaml` | Anonymous KES 10 gift, M-Pesa prompt, thank-you page, email receipt |

## Anonymous donation

`4_anonymous_donation_and_receipt.yaml` runs against the live site and sends a real M-Pesa STK push for **KES 10**. Approve the prompt on the phone. The flow then waits for “Thank you for your gift!” and looks up the receipt on [Maildrop](https://maildrop.cc).

Pass both variables with `-e`:

```bash
maestro test \
  -e DONATION_EMAIL=your-mailbox \
  -e DONATION_PHONE_NUMBER=0700123456 \
  4_anonymous_donation_and_receipt.yaml
```

| Variable | Used for |
| --- | --- |
| `DONATION_EMAIL` | Typed into the donor email field, then used as the Maildrop mailbox in `https://maildrop.cc/inbox/?mailbox=<value>`. Mail sent to `<value>@maildrop.cc` arrives in mailbox `<value>`, so this should be the mailbox name (the part before `@`). |
| `DONATION_PHONE_NUMBER` | Typed into the phone field (the placeholder is `e.g. 0700123456`). This handset must approve the M-Pesa prompt. |

After the thank-you page, the flow refreshes the Maildrop inbox about every 5 seconds, up to 12 times, until a message from `Care Fund Kenya <noreply@carefund.ke>` appears, then opens it and checks the receipt text.

Do not point this flow at a personal inbox. Maildrop mailboxes are public.
