no more than 2 minutes to run your first test.

1. Create your work-space folder "c:\demoWebTest\sample1"
2. Download the cli-exe in this folder
3. Create test file FirstTest.json (see json on the bottom)
4. run this command on powershell/cmd terminal

`.\Spider-cli.exe -t "C:\demoWebTest\sample1\FirstTest.json"`
***

`
{
    "Name": "First Test",
    "Description": "This Test ...",
    "Steps": [
      {
        "Name": "CREATE_SESSION",
        "Type": "CREATE_SESSION",
        "Description": "This step open the browser"
      },
      {
        "Name": "TAKE_SCREENSHOT",
        "Type": "TAKE_SCREENSHOT",
        "Description": "Screenshot after action CREATE_SESSION ",
        "Value": "FirstGoogleSearchTest\\TAKE_SCREENSHOT1.png"
      },
      {
        "Name": "NAVIGATE_URL",
        "Type": "NAVIGATE_URL",
        "Description": "This step open the browser",
        "Param": "http://www.google.com"
      },
      {
        "Name": "TAKE_SCREENSHOT",
        "Type": "TAKE_SCREENSHOT",
        "Description": "Screenshot before action NAVIGATE_URL www.google.com",
        "Value": "FirstGoogleSearchTest\\TAKE_SCREENSHOT2.png"
      },
      {
        "Name": "SET_TEXT",
        "Type": "SET_TEXT",
        "Description": "Write Ecovadis on the search input",
        "Value": "Ecovadis",
        "Selector": {
          "Key": "SearchInput",
          "Name": "Rechercher input",
          "Description": "set a text in this input",
          "Type": "XPATH",
          "SelectorType": "XPATH",
          "Text": "//input[@title='Rechercher'] | //input[@name='q']",
          "Args": null
        }
      },
      {
        "Name": "TAKE_SCREENSHOT",
        "Type": "TAKE_SCREENSHOT",
        "Description": "Screenshot after action NAVIGATE_URL www.google.com",
        "Value": "FirstGoogleSearchTest\\TAKE_SCREENSHOT3.png"
      },
      {
        "Name": "CLICK_BUTTON",
        "Type": "CLICK_BUTTON",
        "Description": "click on the search button",
        "Selector": {
          "Type": "XPATH",
          "SelectorType": "XPATH",
          "Text": "//input[(@name='btnK')][@type='submit']"
        }
      },
      {
        "Name": "TAKE_SCREENSHOT",
        "Type": "TAKE_SCREENSHOT",
        "Description": "Screenshot after action NAVIGATE_URL www.google.com",
        "Value": "FirstGoogleSearchTest\\TAKE_SCREENSHOT4.png"
      },
      {
        "Name": "ASSERT_EXISTS",
        "Type": "ASSERT_EXISTS",
        "Description": "Assert ecovadis.com is first search result",
        "Selector": {
          "Type": "XPATH",
          "SelectorType": "XPATH",
          "Text": "//*[@id='rso']/div[1]/div/div/div/div/div[1]/a[contains(@href,'ecovadis.com')]"
        }
      },
      {
        "Name": "CLICK_BUTTON",
        "Type": "CLICK_BUTTON",
        "Description": "click on the first search result",
        "Selector": {
          "Type": "XPATH",
          "SelectorType": "XPATH",
          "Text": "//*[@id='rso']/div[1]/div/div/div/div/div[1]/a[contains(@href,'ecovadis.com')]"
        }
      },
      {
        "Name": "CLICK_BUTTON",
        "Type": "CLICK_BUTTON",
        "Description": "click on accept cookie button",
        "Selector": {
          "Type": "XPATH",
          "SelectorType": "XPATH",
          "Text": "//a[@class='optanon-allow-all']"
        }
      },
      {
        "Name": "TAKE_SCREENSHOT",
        "Type": "TAKE_SCREENSHOT",
        "Description": "Screenshot after action accepting cookies",
        "Value": "FirstGoogleSearchTest\\TAKE_SCREENSHOT51.png"
      }
    ],
    "FileName": "FirstTest.json"
}
`

***

Bonus
If you want to visualize the html report.
Add a default templated file "Templates\DefaultTemplate.html"

`
<html>

<head>
        <style>
            tr:hover {background-color: #f5f5f5;}
            tr:nth-child(even) {background-color: #f2f2f2;}
            th {
                background-color: #4CAF50;
                color: white;
            }
        </style>
        <title>Automated Web Test</title>
        <img src="https://pbs.twimg.com/profile_images/983650222000701442/OE0gWKtI_400x400.jpg" height="100" width="100" />
</head>

<body>
    <div style="overflow-x:auto;">
        <table style="border: 1px solid black;">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Status</th>
                    <th>Steps</th>
                </tr>

            </thead>
            <tbody>
                {{#Reports}}
                <tr>
                    <td>{{Name}}</td>
                    <td>{{Status}}</td>
                    <td>
                        <div style="overflow-x:auto;">
                            <table style="border: 1px solid black;">
                                <tr>
                                    <th>Name</th>
                                    <th>Status</th>
                                    <th>Screenshot</th>
                                </tr>
                                {{#Steps}}
                                <tr>
                                    <td>{{Name}}</td>
                                    <td>{{Status}}</td>
                                    <td> {{#ImageBase64}} <img src="data:image/png;base64, {{ImageBase64}}" width="50"
                                            height="50" /> {{/ImageBase64}}</td>
                                </tr>
                                {{/Steps}}
                            </table>
                        </div>
                    </td>
                </tr>
                {{/Reports}}
            </tbody>
        </table>
    </div>
</body>

</html>
`
5. run the same command with additional params
`
.\Spider-cli.exe -t "C:\demoWebTest\sample1\FirstTest.json" -r C:\demoWebTest\Templates\DefaultTemplate.html 
`
open the html/pdf file in the results directory

