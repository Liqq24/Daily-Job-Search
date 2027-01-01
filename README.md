# Daily job search

A private job search page that runs inside your own Claude account. Press one button and Claude searches the web for new adverts that fit your profile, in the cities and remote options you choose. It can also write a CV for each job and save it as PDF or Word.

This is an independent project. It is not made or endorsed by Anthropic.

## What it does

- Searches for jobs near your cities, remote in your country, or remote abroad
- Rates each job and says why it fits and what to watch out for
- Keeps jobs with no confirmed date in a separate list, because they are often out of date
- Lets you save, hide or mark jobs as applied, and tidies away old ones
- Writes a CV for a job in the language of the advert, using only the facts you give it
- Prepares an application: cover letter, experience summary, work history, answers to questions on the form and a typical salary range, ready to copy
- Can also search Indeed, if you connect it (optional)

## What you need

A Claude account that can create artifacts, search the web, and let an artifact store data and use Claude. Features differ by plan and change over time. If Claude says it cannot do one of the steps below, your account may not have that feature.

Opening `index.html` straight from your computer, or hosting it on GitHub Pages, will not work. The page needs Claude for searching, saving your data and saving files.

## Set it up

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Start a new chat in Claude and attach these files from the `app` folder: `index.html`, `capabilities.json`, and from `app/fonts`: `cv.json`, `cv-regular.ttf`, `cv-bold.ttf`, `OFL.txt`.
3. Paste this message:

   > Create a new private artifact from these files, without changing them. Use the title "Daily job search". Serve index.html as the page. Serve cv.json, cv-regular.ttf, cv-bold.ttf and OFL.txt from a folder called fonts. Give the artifact exactly the capabilities in capabilities.json, and don't publish that file. Then give me the link.

4. Open the link, fill in the setup form and press **Search now**. Claude asks for your permission the first time.

### Add Indeed (optional)

1. Connect **Indeed** in your Claude connector settings. You need an Indeed account.
2. In the app, scroll down to **Rules** and switch on **Also search Indeed**.
3. Press **Search now** and allow the page to use Indeed when Claude asks.

Short search words work best. Leave the box empty and Claude picks them for you. Indeed limits how often it can be asked, so each search tries 12 combinations of word and place, and the next one goes on from there. Indeed covers some countries and kinds of work better than others, so the web search always runs as well.

### On your phone

To keep it on an iPhone, open the link in Safari and choose **Share > Add to Home Screen**.

## Good to know

- **It uses your Claude limits.** Every search and every CV counts towards your own plan. More places means more use.
- **It cannot open adverts.** It works from search results, so some links will be dead. Always open the advert before you apply.
- **Check every CV and application.** Claude is told not to invent anything, but it can still make mistakes. Read the notes it adds. The salary range is only what similar jobs seem to pay, not advice.
- **You send applications yourself.** The app never fills in or submits a form.
- **PDF letters.** The PDF font covers Latin, Greek and Cyrillic. For other scripts, save as Word.

## Your data

Your profile, CV and jobs are stored with your own artifact, which starts private. They are not in this repository, and its author cannot see them. Your profile is sent to Claude with each search, and your CV text when you press **Write CV** or **Prepare application**. The CV text is not used in web searches. If you switch on Indeed, your search words and places are sent to Indeed.

Never add your own CV or profile to a public copy of this repository.

## Files

| File | What it is |
|---|---|
| `app/index.html` | The whole app |
| `app/capabilities.json` | What the page is allowed to use: private storage, Claude with web search, saving files, and the Indeed connector |
| `app/fonts/` | The font used in PDF files, with its measurements |

## Using this project

This is a personal project. You are welcome to read the code, and to copy the files into your own Claude account and adapt them for your own private use. If you want to publish your own version, share a changed copy or use it commercially, please ask first by [opening an issue](../../issues).

The app is provided as is, with no guarantee that it works or that its results are correct.

The fonts in `app/fonts` are not covered by this. They have their own licence, the SIL Open Font License (see [`OFL.txt`](app/fonts/OFL.txt)).
