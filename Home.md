# Welcome to the SimpleWPF wiki!

The purpose of this repository is to learn more about deploying a .NET 8 application using GitHub Actions and a local self-hosted runner.

## Got the build action to work on 10/19/2024

However, I had to comment out a lot of the code in the dotnet-desktop.yml to make it work. Here's what I had to comment out:

### In the env section

I commented out these three things:

- Test_Project_Path
- Wap_Project_Directory
- Wap_Project_Path

More on that impact below

### Executing unit tests

There are no unit tests, because the C# code doesn't do anything at this point, so there's no point in having unit tests.

### The Signing Certificate

At this point I don't have a signing certificate, so I've commented that out. I've no idea how I could get a free signing certificate. Maybe I could create one on my desktop with a self-signed certificate.

### The App Package section

I commented out the Create the app package section, which involves $env:Wap_Project_Path. At this point I don't know what that means and whether I'd need that in a home environment or at DOH.

### Remove the pfx

This would be done if the GitHub Action pulled a copy of the certificate out of something, like Azure Key Vault. Perhaps if the certificate is a self-signed certificate that step wouldn't be necessary, anyway.

### Upload the MSIX package

I've commented out this. This involves env.Wap_Project_Directory, which brings me back to needing to know more about this whole App Package.

## Final thoughts

I need to remind myself that I wrote this app using .NET 8. The WPF apps at DOH are all written in the older .NET Framework 4.5.2, so some of these things, like the use of MSBuild, may require different parameters. Or, it may mean upgrading those WPF apps to .NET 8.