Bucklescript need to be configured through a facet.

# Facet creation

## Automatic facet detection

Idea automatically detect when a bucklescript facet is needed. It is based on the presence of a `bsconfig.json` file at the root directory.

When the file is detected and there is no facet defined, a popup is shown:

[[img/facet_popup.png]]
 
You can click on the link and add the facet to the module:

[[img/add_facet.png]]

## Adding a facet manually

Open the project structure ([[img/proj_struct.png]]), and go to the facet entry:

[[img/facet_menu.png]]

Click the plus and select your module.

You can now configure bucklescript, the bs location must point to a `bs-platform` directory inside a `node_modules`:

[[img/bs_facet.png]]