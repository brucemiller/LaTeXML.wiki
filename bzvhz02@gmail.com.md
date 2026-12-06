[Video](https://www.youtube.com/watch?v=THb5SassY1k)

This page explains Google Analytics for websites, and what you need to do to get
started.

Google Analytics measures events to help you learn about your performance. For
example, you can use Google Analytics to measure web traffic, insights about
your audience, and how they interact with your website.

> [!TIP]
> **Tip:** Before you begin, read about the [tagging options for
> developers](https://developers.google.com/analytics/devguides/collection/ga4/tag-options).

Here's a high-level overview of the process:

![Google Analytics web setup flow](https://developers.google.com/analytics/devguides/collection/ga4/img/web-setup-flow.png)

## Set up your account

Here's an overview of the steps to set up your Google Analytics account for data
collection:

1. If you don't already have one, [create a Google Analytics
   account](https://support.google.com/analytics/answer/9304153#account).
2. After creating an account, [create a new
   property](https://support.google.com/analytics/answer/9304153#property&zippy=%2Cweb). Properties are like containers that hold the data you collect.
3. Once you've created a new property, [add a web data stream](https://support.google.com/analytics/answer/9304153#stream&zippy=%2Cweb) that sends the data from your website to the property.

## Tag your website

When you have a Google Analytics account with a web data stream, you're ready to
tag your site and start collecting data.

Google recommends using
[Google Tag Manager](https://support.google.com/tagmanager/answer/14842164).
With Tag Manager, you can make changes to your tagging configuration and
push them to your site automatically, without needing to change your code
every time.

For information on other tagging options, see [tagging
for Google Analytics](https://developers.google.com/analytics/devguides/collection/ga4/tag-options).

## Next steps

After setting up your tag, customize and verify your measurement:

1. [Set up events](https://developers.google.com/analytics/devguides/collection/ga4/events.md.txt) to measure user interactions and key events (such as purchases or sign-ups).
2. [Verify and troubleshoot your
   setup](https://developers.google.com/analytics/devguides/collection/ga4/troubleshoot) to confirm that data arrives in real time in DebugView and diagnose common issues.