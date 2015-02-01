### PageSpeed Insights!

[PageSpeed Insights!](https://developers.google.com/speed/pagespeed/insights/) is used to measure the performance.

### Measures with ngrok

1. Download and install [ngrok](https://ngrok.com/) to make the local server accessible remotely.

  ``` bash
  $> cd /path/to/the-project-folder
  $> ngrok 8080
  ```

1. Copy the public URL ngrok gives you and try running it through PageSpeed Insights!

Before the optimizations, I measured these performances : 

![pageSpeedInsightsWithNgrokMobileBeforeOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithNgrokMobileBeforeOpt.png)

![pageSpeedInsightsWithNgrokDesktopBeforeOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithNgrokDesktopBeforeOpt.png)

I measured these performances after the optimizations :

![pageSpeedInsightsWithNgrokMobileAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithNgrokMobileAfterOpt.png)

![pageSpeedInsightsWithNgrokDesktopAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithNgrokDesktopAfterOpt.png)

*In this scenario, the performance depends on your connection.*

### Measures with github pages

The url of github page is [http://rachkoud.github.io/frontend-nanodegree-mobile-portfolio/dist/index.html](http://rachkoud.github.io/frontend-nanodegree-mobile-portfolio/dist/index.html), I measured theses performance after the optimizations :

![pageSpeedInsightsWithGithubPagesMobileAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithGithubPagesMobileAfterOpt.png)

![pageSpeedInsightsWithGithubPagesDesktopAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithGithubPagesDesktopAfterOpt.png)

*In this scenario, we can't control the server, so we can fix the last warnings.*

### Measures with Heroku

I've installed the online porfolio as a nodejs app in Heroku and finally get the score 100/100! You will find more information here [to setup Heroku](https://github.com/rachkoud/frontend-nanodegree-mobile-portfolio/wiki/Heroku-Setup). I measured theses performance after the optimizations :

![pageSpeedInsightsWithHerokuMobileAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithHerokuMobileAfterOpt.png)

![pageSpeedInsightsWithHerokuDesktopAfterOpt.png](https://raw.githubusercontent.com/rachkoud/frontend-nanodegree-mobile-portfolio/optimization/wiki/images/pageSpeedInsightsWithHerokuDesktopAfterOpt.png)

*The application must be loaded one time to get the best performance.*
