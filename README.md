# N8N Google Maps Lead Scraper with Apify

Automated lead generation workflow using N8N, Apify Google Maps Scraper API, and Google Sheets integration. Scrape business listings from Google Maps and export to spreadsheets for marketing and sales prospecting.

## Overview

This N8N workflow automates the process of scraping business data from Google Maps using Apify's Google Maps Scraper API and automatically exports the results to Google Sheets. Perfect for lead generation, market research, and business development.

## Features

- **Automated Lead Scraping**: Scrape business listings from Google Maps based on search queries and location
- **Comprehensive Data Extraction**: Extracts 40+ data points including:
  - Business name, category, and description
  - Address (full address, street, city, postal code, country)
  - Contact information (phone, website)
  - Location coordinates
  - Reviews count and ratings
  - Opening hours
  - And much more!
- **Google Sheets Integration**: Automatically append scraped data to Google Sheets for easy access and further processing
- **Customizable Search Parameters**: Configure search terms, location, and result limits
- **No Coding Required**: Simple N8N workflow that anyone can use

## Workflow Overview

The workflow consists of 4 main steps:

1. **Manual Trigger**: Start the workflow manually
2. **Google Maps Scraper (Apify API)**: Sends a POST request to Apify's "Run Actor" endpoint to start scraping
3. **Wait**: Waits 10 seconds for the scraping job to complete
4. **Grab Results**: Retrieves the scraped data from Apify's dataset endpoint
5. **Append to Google Sheets**: Automatically saves all results to your Google Sheet

![N8N Workflow](N8N%20Workflow.png)

## Prerequisites

Before setting up this workflow, you'll need:

1. **N8N Instance**: Self-hosted or cloud instance of N8N
   - [N8N Installation Guide](https://docs.n8n.io/hosting/)
2. **Apify Account**: Free or paid account
   - [Sign up for Apify](https://apify.com/)
3. **Google Account**: For Google Sheets integration
4. **Google Sheets API Access**: OAuth2 credentials configured in N8N

## Setup Instructions

### 1. Apify Setup

#### Create Google Maps Scraper Actor

1. Log in to your [Apify account](https://console.apify.com/)
2. Navigate to **Actors** in the left sidebar
3. Search for "Google Maps Scraper" (by compass)
4. Click on **compass/crawler-google-places**

![Google Maps Scraper APIFY](Google%20Maps%20Scraper%20APIFY.png)

#### Get API Endpoints

1. In the Actor page, click on the **API** tab
2. You'll find two important endpoints:

![API Endpoints Link](API%20Endpoints%20link.png)

**a) Run Actor Endpoint** - Used to trigger the scraping job:
```
https://api.apify.com/v2/acts/compass~crawler-google-places/runs?token=YOUR_API_TOKEN
```

![Run Actor Endpoint](Run%20Actor%20endpoint.png)

**b) Get Last Run Dataset Items Endpoint** - Used to retrieve the results:
```
https://api.apify.com/v2/acts/compass~crawler-google-places/runs/last/dataset/items?token=YOUR_API_TOKEN
```

![Get Last Run Dataset Items Endpoint](Get%20last%20run%20dataset%20items%20endpoint.png)

3. Copy your API token from the Apify dashboard under **Settings > Integrations > API Token**

### 2. Google Sheets Setup

1. Create a new Google Sheet or use an existing one
2. Note the Sheet ID from the URL: `https://docs.google.com/spreadsheets/d/SHEET_ID/edit`
3. In N8N, configure Google Sheets OAuth2 credentials:
   - Go to **Settings > Credentials**
   - Add **Google Sheets OAuth2 API**
   - Follow the authentication flow

### 3. N8N Workflow Import

1. Download the workflow file: `Google Maps Scraper using Apify.json`
2. In N8N, go to **Workflows**
3. Click **Import from File**
4. Select the downloaded JSON file
5. The workflow will be imported with all nodes configured

### 4. Configure Workflow Nodes

#### Node 1: Google Maps Scraper (HTTP Request)

Update the following in the JSON body:

```json
{
  "locationQuery": "Abu Dhabi, UAE",        // Change to your target location
  "searchStringsArray": ["schools"],        // Change to your search term
  "maxCrawledPlacesPerSearch": 10,         // Adjust the number of results
  "language": "en"
}
```

**Important**: Replace the API token in the URL with your own Apify API token.

#### Node 2: Wait

The default wait time is 10 seconds. Adjust if needed based on:
- Number of results (more results = longer wait time)
- Apify account tier (free tier may be slower)

Recommended wait times:
- 1-10 results: 10 seconds
- 11-50 results: 20-30 seconds
- 51-100 results: 40-60 seconds

#### Node 3: Grab Results (HTTP Request)

Replace the API token in the URL with your own Apify API token.

#### Node 4: Append Row in Sheet

1. Select your Google Sheets credentials
2. Choose your spreadsheet from the dropdown
3. Select the sheet (tab) where data should be appended
4. The column mapping is set to **Auto-map input data** (all fields will be automatically mapped)

![Scraped Information](Scraped%20Information.png)

## Data Fields Extracted

The workflow extracts the following fields from Google Maps:

![Columns Scraped](Columsn%20that%20we%20scraped.png)

### Business Information
- `title`: Business name
- `categoryName`: Primary category
- `categories`: All categories (array)
- `price`: Price range
- `subTitle`: Additional business description

### Location Data
- `address`: Full address
- `street`: Street name
- `neighborhood`: Neighborhood/area
- `city`: City name
- `state`: State/region
- `postalCode`: Postal/ZIP code
- `countryCode`: Country code
- `location`: Coordinates (lat/lng)

### Contact Information
- `phone`: Formatted phone number
- `phoneUnformatted`: Unformatted phone number
- `website`: Business website URL

### Ratings & Reviews
- `totalScore`: Average rating
- `reviewsCount`: Number of reviews
- `reviewsTags`: Common review themes

### Additional Data
- `url`: Google Maps URL
- `placeId`: Unique Google Place ID
- `cid`: Customer ID
- `fid`: Feature ID
- `openingHours`: Business hours
- `imageUrl`: Main business image
- `imagesCount`: Total number of images
- `scrapedAt`: Timestamp of scraping
- `rank`: Position in search results
- `isAdvertisement`: Whether it's a sponsored listing
- `permanentlyClosed`: Closure status
- `temporarilyClosed`: Temporary closure status

## How to Use

1. Open the N8N workflow
2. Click on **Execute Workflow** (manual trigger)
3. The workflow will:
   - Send a request to Apify to start scraping
   - Wait for the job to complete (10 seconds by default)
   - Fetch the scraped results
   - Append all results to your Google Sheet

4. Check your Google Sheet to see the newly added leads!

## Customization Options

### Change Search Parameters

In the **Google Maps Scraper** node, you can customize:

```json
{
  "locationQuery": "New York, USA",           // Target location
  "searchStringsArray": ["restaurants"],      // Search terms (can add multiple)
  "maxCrawledPlacesPerSearch": 50,           // Max results (up to 500)
  "language": "en",                          // Language code
  "skipClosedPlaces": true,                  // Skip closed businesses
  "scrapeReviewsPersonalData": true,         // Include reviewer data
  "maxImages": 5,                            // Number of images to scrape
  "scrapeContacts": true,                    // Enable contact enrichment
  "scrapeSocialMediaProfiles": {             // Social media scraping
    "facebooks": true,
    "instagrams": true,
    "youtubes": true
  }
}
```

### Multiple Search Terms

You can scrape multiple business types in one run:

```json
{
  "searchStringsArray": ["restaurants", "cafes", "bakeries"]
}
```

### Advanced Filters

Add filters to refine results:

```json
{
  "minStars": 4.0,                           // Minimum rating
  "skipClosedPlaces": true,                  // Skip permanently closed
  "categoryMustMatch": ["Restaurant"],       // Must match category
  "titleMustNotInclude": ["Closed"]          // Exclude by title
}
```

## Troubleshooting

### Issue: No data returned after waiting

**Solution**:
- Increase the wait time in the **Wait** node
- Check if the Apify job completed successfully in the Apify dashboard
- Verify your API token is correct and has sufficient credits

### Issue: Google Sheets not updating

**Solution**:
- Verify Google Sheets credentials are properly configured
- Check if the Sheet ID is correct
- Ensure the sheet tab exists and is accessible

### Issue: API rate limits

**Solution**:
- Apify free tier has limits. Consider upgrading or spacing out your requests
- Add longer wait times between workflow executions

### Issue: Missing data fields

**Solution**:
- Some fields may be empty if Google Maps doesn't have that information
- Enable additional scraping options in the Apify configuration (e.g., `scrapePlaceDetailPage: true`)

## Cost Considerations

Apify uses a pay-per-event pricing model:

- **Actor start**: $0.007 per run
- **Place scraped**: $0.004 per place
- **Additional add-ons**:
  - Contact enrichment: $0.002 per place
  - Social media enrichment: $0.10 per 1,000 profiles
  - Reviews: $0.0005 per review

**Example**: Scraping 100 places costs approximately $0.40-$0.50 USD

Apify offers free tier credits monthly. Check their [pricing page](https://apify.com/pricing) for details.

## Use Cases

- **B2B Lead Generation**: Find potential clients in specific industries
- **Market Research**: Analyze competitor locations and ratings
- **Sales Prospecting**: Build targeted outreach lists
- **Local SEO**: Gather business data for local market analysis
- **Event Planning**: Find venues, caterers, or vendors in specific locations
- **Franchise Analysis**: Research franchise locations and performance

## License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter any issues or have questions:

1. Check the [N8N Documentation](https://docs.n8n.io/)
2. Review [Apify Google Maps Scraper Documentation](https://apify.com/compass/crawler-google-places)
3. Open an issue in this repository

## Acknowledgments

- [N8N](https://n8n.io/) - Workflow automation platform
- [Apify](https://apify.com/) - Web scraping and automation platform
- [Google Maps Platform](https://developers.google.com/maps) - Source of business data

---

**Note**: Always ensure you comply with Google's Terms of Service and local data protection regulations when scraping and using business data. This tool is for legitimate business purposes only.
