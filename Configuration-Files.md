SES can be configured via JSON files with the following structure:

```
{
  "serverUrl" : "https://misp.example.org",
  "authToken" : "SECRET",
  "name"      : "Organization Name",
  "logo"      : "data:image/jpeg;base64,..."
}
```

The `serverUrl` should point to your MISP instance. An `authToken` is available under your profile page when logged into the MISP server.

![](https://user-images.githubusercontent.com/1039940/41986622-f6ac3d8e-7a36-11e8-8628-ef73a4504295.png)

The `name` and `logo` fields are just used to render the current configuration in a user-friendly way, effectively "white-labeling" the extension for your organization.

The easiest way to create a configuration file is using the SES extension. After installing it, the settings page should appear. Click 'Advanced' and edit the fields. Then click 'Export' to download the json file.

![](https://user-images.githubusercontent.com/1039940/41912985-7b23a670-7950-11e8-9a89-7bce679781a3.png)