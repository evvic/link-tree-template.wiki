To get a "free" domain name, we will use a sub-domain service like no-ip.

# Signup
- you must signup to create this hostname ([noip.com](https://www.noip.com/sign-up))

# Pick a hostname
- click the "Create Hostname" button
- for this example, I am using `ewic.servebeer.com`

# Link to your GitHub pages
![image](https://github.com/user-attachments/assets/58590d12-5618-4fa2-95cb-22f8f340a2fb)

- Here I set the target to my GitHub pages, `evvic.github.io`

# Setup GitHub Pages

- in your own link-tree repo, navigate to it's **settings**
- in the **settings** navigate to **Pages**

## Workflow

- under "Build and Deployment" select GitHub Actions
- choose a preset action to deploy your website or make a custom one
  - in this example I just use the preset static HTML because I am not using a JS framework

## Custom Domain
![image](https://github.com/user-attachments/assets/bbfeee08-f4e7-458e-93b1-325a206213e7)

- simply paste the domain name from no-ip into the box and click save
- after verifying the DNS check, you should be able to access the webpage through the domain name!

