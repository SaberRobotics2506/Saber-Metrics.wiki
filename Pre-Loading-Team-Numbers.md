# Pre-Loading Team Numbers

When scouting a match, our team assigns assigns 6 scouters (one scouter per team) to scout different teams on the field. When we scouted our first regional matches we noticed that our scouters were accidentally selecting the same teams resulting in conflicting data entries and data loss. To solve this issue, our backed team came up with the idea of pre-loading the team numbers into the application. This is easier said than done!

## Accessing TBA-APIv3

In order to access the team numbers that are in a specific match we need to scrape data from the TBA API. The version of the API you will want to be scraping from is [TBA-APIv3](https://www.thebluealliance.com/apidocs/v3) which is the most recent version at the time of writing this wiki. In order to scrape the API you will need to create a myTBA account with [The Blue Alliance](https://www.thebluealliance.com/) by connecting TBA to your Google account.

### Generating an API Key

### Safely storing your API key
