# Workflows

We at #ASKnet have been able to gain a lot of experience from Git platforms and have developed some useful workflows along the way. If necessary, please check this section before asking questions that have already been answered many times. Feel free to help yourself from the toolbox and expand it.

## Repository

We typically use the following workflow to either add content or make technical changes. Each of these has its own storage, called a branch. Changes can be made in this without changing the branch/location for the public site. The branch for the published page is called: "Main". For the content changes "Content" and for the technical ones "Development".

![git workflow](images/git-workflow.jpg)

### Main Branch

> :information_source: If the content is changed on the Main Branch, then the public site is also changed with it.

Changes are also never made directly to the Main Branch. They are always made to the respective branch: Content or Development. Only with a so-called Pull Request (Review) the changes are transferred from the Development or Content Branch to the Main Branch and thus the public website is changed.

### Development Branch

All technical changes are made in the development branch. Be it HTML, CSS or Javascript. Once all the changes are made, they are transferred to the Main and Content Branches. This is called a merge and is organized in a pull request and performed transparently. More information about [Pull Request](#Pull-Request).

### Content Branch

If images, texts or documents are to be changed or added, they are initially stored in the Content Branch and only transferred to the Main Branch with a pull request.

To do this, you must switch to the Content Branch before making any changes.

![open branch selection](../images/content-changes/open-branch-selection.png)

![choose content branch](../images/content-changes/choose-content-branch.png)

![change content](../images/content-changes/change-content.png)

### Pull Request
