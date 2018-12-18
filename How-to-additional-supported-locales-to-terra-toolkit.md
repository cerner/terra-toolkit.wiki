This guide walks through the developer steps needed to add a new locale / translations into terra-ui ecosystem.

First, make a new branch in [terra-toolkit](https://github.com/cerner/terra-toolkit) and add the new locale to the [i18nSupportedLocales](https://github.com/cerner/terra-toolkit/blob/master/scripts/aggregate-translations/i18nSupportedLocales.js) file. Push this branch up to GitHub.

Next, make a new branch in [terra-dev-site](https://github.com/cerner/terra-dev-site) and update the terra-toolkit reference in the package.json to point to the terra-toolkit git branch that has the previous changes on it. e.g. `"terra-toolkit": "git://github.com/cerner/terra-toolkit.git#swedish-translations-support",`

Next, add the translations to the components in the individual component translations directory for the repo you are working in ([terra-core](https://github.com/cerner/terra-core), [terra-framework](https://github.com/cerner/terra-framework), [terra-clinical](https://github.com/cerner/terra-clinical)).

Update the root package.json in the repo you are working in to point to the branch you've created in terra-toolkit and terra-dev-site.

Add locales to the `terra-dev-site/site.config.js` file. e.g. `locales: ['ar', 'en', 'en-US', 'en-GB', 'es', 'es-US', 'es-ES', 'de', 'fi-FI', 'fr', 'fr-FR', 'nl', 'nl-BE', 'pt', 'pt-BR', 'sv', 'sv-SE'],`
  * If the repo you are working in doesn't have a terra-dev-site site config, create the directory and config and add the locale config.

```js
const siteConfig = {
  appConfig: {
    locales: ['ar', 'en', 'en-US', 'en-GB', 'es', 'es-US', 'es-ES', 'de', 'fi-FI', 'fr', 'fr-FR', 'nl', 'nl-BE', 'pt', 'pt-BR', **'sv', 'sv-SE'**],
  },
};

module.exports = siteConfig;
```

After this setup, when you run `npm start` in the repo, you may see some errors in webpack compilation about missing translations but the webpack compilation should complete successfully. terra-dev-site pulls in packages from terra-framework and those packages will not have the translations yet for the new locale you are adding.
However, these compliation errors don't prevent the ability to verify the new locale additions.

Navigate to the dev server and a page that has your translated component on it. Click on the settings dropdown and select the new locale. You should be able to see the translations for the component update for the new locale.

After code has been reviewed and functionally verified, change the package.json references to terra-toolkit and terra-dev-site back to their respective versions. Then you can merge the PR down.

Next, you can delete the terra-dev-site branch that referenced terra-toolkit via a branch.

Then you can merge the terra-toolkit branch down.

You should cut a release on the terra-toolkit and component repos on the same day so the new locale changes roll out in sync to consumers.
