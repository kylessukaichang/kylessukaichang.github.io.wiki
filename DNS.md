* GitHub
  * [Configuring a custom domain for your GitHub Pages site][1]  
    * [Managing a custom domain for your GitHub Pages site][2]  
      * [About custom domain configuration][3]  
        * Make sure you add your custom domain to your GitHub Pages site before configuring your custom domain with your DNS provider.  
          * Configuring your custom domain with your DNS provider without adding your custom domain to GitHub could result in someone else being able to host a site on one of your subdomains.  
        * The dig command, which can be used to verify correct configuration of DNS records, is not included in Windows. 
          * Before you can verify that your DNS records are configured correctly, you must install [BIND][4].
        * Note: DNS changes can take up to 24 hours to propagate.


[1]:https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/configuring-a-custom-domain-for-your-github-pages-site
[2]:https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site  
[3]:https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/managing-a-custom-domain-for-your-github-pages-site#about-custom-domain-configuration  
[4]:BIND