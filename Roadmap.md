# Roadmap for Drupal Yjs

## Basic
* Create a basic prosemirror, quilljs or Gutenberg editor instance
* Create the field formatters needed (See presentation) — might not be needed for Gutenberg as that has a module
* Create the security hash and expose via JS settings per editor instance
* Connect everything to a Yjs instance
* Ensure that publish button, publishes but creates the session around

## Advanced
* Expose the necessary user information so that awareness works
* Create a JS editor that simultaneously attaches to several fields OR have one Yjs document that can be extended hierarchically [to support structured content] => No. 1 Drupal requirement
* Re-Create a comments plugin so that inline commenting is possible. (Store as selection in a different Ydoc)