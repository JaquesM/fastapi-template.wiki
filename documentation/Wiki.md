# How to Contribute to the Documentation

<br /><br />

Maintaining clear and organized documentation is essential to the project's success. This page explains how to contribute to the documentation, including formatting standards, how to update the files in the repository, and best practices to keep everything synchronized and relevant.

---


<br /><br />

## Contents

1. [**Markdown Standards**](#1-markdown-standards)  
2. [**Documentation Structure**](#2-documentation-structure)  
3. [**Updating the Documentation in the Repository**](#3-updating-the-documentation-in-the-repository)  
    - 3.1 [Cloning the Wiki Repository](#31-cloning-the-wiki-repository)  
    - 3.2 [Making Changes](#32-making-changes)  
    - 3.3 [Updating the Submodule in the Main Repository](#33-updating-the-submodule-in-the-main-repository)  
4. [**Best Practices**](#4-best-practices)  
5. [**Quality Standards**](#5-quality-standards)  
6. [**Recommended Tools**](#6-recommended-tools)


<br /><br />

## 1. Markdown Standards

Follow these standards to maintain consistency in the documentation:

- **Headers**:
  - Use `#` for main headers, `##` for subheaders, and so on.
- **Lists**:
  - Use `-` or `*` for unordered lists.
  - Use `1.` for ordered lists.
- **Links**:
  - Format: `[Link Text](URL)`.
  - Internal links should point to other Wiki pages or sections within the same page.
- **Code Snippets and Commands**:
  - Use ``` for larger code blocks.
  - Use `` for inline code.
- **Language Specific Code Blocks**:
  - Use ```bash for bash code.
  - Use ```ts for TypeScript code.
  - Use ```mermaid to display visual diagrams.
  - Use ```plaintext for folder structures or plain text.
- **Images**:
  - Place images in the proper repository folder, `/images`, before referencing them.
  - Format: `[[/path/to/image.png|Image Description]]`.
- **Notes**:
  - Highlight important points using **bold** or *italic* formatting where appropriate.

<br /><br />

## 2. Documentation Structure

Keep the pages organized according to the existing structure described in the `_Sidebar.md` file. Add new pages only when necessary and include a link to them in the appropriate section.

<br /><br />

## 3. Updating the Documentation in the Repository

The documentation is linked as a submodule in the main repository. To make updates, follow these steps:

<br />

### 3.1 Cloning the Wiki Repository

If you haven’t cloned the submodule yet:

```bash
# Clone the main repository with submodules
git clone --recurse-submodules https://github.com/JaquesM/fastapi-template.wiki.git

# Navigate to the Wiki submodule directory
cd wiki
```

If you've already cloned the repository and need to initialize the submodule:

```bash
git submodule update --init --recursive
```

<br />

### 3.2 Making Changes

1. Navigate to the submodule directory:

```bash
cd wiki
```

2. Edit the documentation files as required.

3. Stage and commit your changes:

```bash
git add .
git commit -m "Documentation update: [description of the change]"
```

4. Push your changes to the remote repository:

```bash
git push
```

<br />

### 3.3 Updating the Submodule in the Main Repository

After pushing the changes to the Wiki repository, update the submodule in the main repository:

```bash
# Navigate back to the main repository
cd ..

git add wiki
git commit -m ":books: docs(Page): [description of the update]"
git push
```

<br /><br />

## 4. Best Practices

- **Review Before Committing**: Always read through your changes to ensure clarity and correctness.
- **Avoid Duplication**: Check if the information you want to add is already present elsewhere.
- **Keep It Simple**: Explain concepts in a clear and concise manner.
- **Integration and Cross-Referencing**: Reference other parts of the documentation whenever possible.
- **Regular Updates**: Revisit and update pages to keep them relevant.

<br /><br />

## 5. Quality Standards

All contributions should:

1. Align with the project’s objectives.
2. Follow the Markdown style guide described above.
3. Be reviewed by another team member before merging into the repository.

<br /><br />

## 6. Recommended Tools

- **Markdown Editor**: Use editors like VS Code with Markdown extensions such as [**Markdown All in One**](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one).
- **Local Preview**: Check the documentation preview in your editor to avoid formatting errors. In VS Code, use the command `Ctrl+K` + `V`.
- **Image Manager**: Ensure images are properly named and organized before including them in the documentation.

--- 

Follow this guide to ensure the documentation remains a valuable resource for all project members!
