The `AuthLoginComponent` is the default login mask that you see when logging into a Zeta website.

## Using a different login mask
You can use another component by setting `auth.AuthComponent.component` when loading the website.

## Link privacy information
There's a privacy button inside the login mask. Whether this button is visible and which URL it opens can be configured inside the environment file, setting the `getPrivacyLink?(lang: string): string;` function from the `ZetaProjectOptions`.
This function must return the URL to the privacy website depending on a language parameter. If defined, the auth-login mask shows a corresponding button.