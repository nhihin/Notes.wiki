## Creating a Shiny App

- Refer to [Shiny documentation](https://shiny.rstudio.com/tutorial/) for tutorials on how to create a Shiny app. 

## Deploying a Shiny App on shinyapps.io (Easy Method)

- **NOTE**: Deploying an app is much easier to shinyapps.io compared to the Docker + Google Cloud Run method that will be described later. I would recommend this route unless the memory limits on the free tier are inadequate. Unfortunately, the paid plans for shinyapps.io are quite expensive compared to other providers (e.g. AWS, Google Cloud Run) but I guess it might be worth it for the convenience in some cases. 

- Create an account on shinyapps.io. 
- Install the `rsconnect` package on R (`install.packages("rsconnect")`). 
- Authorise your computer to connect to your shinyapps.io account by copying the command that shinyapps.io gives you. It should look something like this:

```
rsconnect::setAccountInfo(name='nhin', token='ASDFASDFASDF', secret='ASDFASDFASDFASDF')
```

- Now when you are in your Shiny app project in RStudio, you can use the blue-coloured button next to the "Run App" button to deploy your Shiny app (see screenshot below), and follow the instructions in the prompt. 

![](https://i.imgur.com/kCs7cNv.png)

- Note that the free tier on shinyapps.io only allows for 1Gb RAM max, but sometimes the default option is not set to 1Gb. To enable this, log in to shinyapps.io in a web browser, go to `Applications > (Click on the name of your app) > Settings` and change the `Instance Size` to Large. 

![](https://i.imgur.com/5SnTEFZ.png)

## Deploying a Shiny App on Google Cloud Run

- To deploy a Shiny app on Google Cloud Run or any other online provider (e.g. AWS, Heroku etc), the app first needs to be deployable from a container, i.e. Docker. 

### Running Shiny App in Docker

- Refer to https://www.statworx.com/at/blog/how-to-dockerize-shinyapps/ for details of the method used. 

- First, open a text editor and create a file named `Dockerfile` containing the following information:

```
# get shiny serves plus tidyverse packages image
FROM rocker/shiny-verse:latest

# system libraries of general use
RUN apt-get update && apt-get install -y \
    sudo \
    pandoc \
    pandoc-citeproc \
    libcurl4-gnutls-dev \
    libcairo2-dev \
    libxt-dev \
    libssl-dev \
    libssh2-1-dev 

## update system libraries
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get clean

# install R packages required 
# (change it dependeing on the packages you need)
# RUN R -e "install.packages('shiny', repos='http://cran.rstudio.com/')"
# RUN R -e "devtools::install_github('andrewsali/shinycssloaders')"
# RUN R -e "install.packages('lubridate', repos='http://cran.rstudio.com/')"
# RUN R -e "install.packages('magrittr', repos='http://cran.rstudio.com/')"
# RUN R -e "install.packages('glue', repos='http://cran.rstudio.com/')"
# RUN R -e "install.packages('DT', repos='http://cran.rstudio.com/')"
# RUN R -e "install.packages('plotly', repos='http://cran.rstudio.com/')"
# RUN R -e "install.packages('Seurat', repos='http://cran.rstudio.com/')"

# copy the app to the image
# Change this according to the files that need to be copied
COPY scRNAseq_UMAP.Rproj ./app
COPY app.R ./app
COPY diet_aorta.rds ./app
COPY diet_heart.rds ./app
COPY diet_skin.rds ./app
COPY geneList.rds ./app
## renv.lock file
COPY renv.lock ./renv.lock

# install renv & restore packages
RUN Rscript -e 'install.packages("renv")'
RUN Rscript -e 'renv::consent(provided = TRUE)'
RUN Rscript -e 'renv::restore()'

# select port
EXPOSE 3838

# run app
CMD ["R", "-e", "shiny::runApp('/app', host = '0.0.0.0', port = 3838)"]
```

- The next step is to build the Docker image as follows:

```
docker build -t my-shinyapp-image . 
```

- Lastly, the container can be started by running the following:

```
docker run -d --rm -p 3838:3838 my-shinyapp-image
```

- By going to `localhost:3838` in a web browser, you should be able to see the Shiny app. 

### Setting up Google Cloud Run

TBC