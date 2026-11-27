# Awesome Invenio

A curated list of awesome InvenioRDM and Invenio extensions, overlays and resources.

Inspired by [awesome-python](https://github.com/vinta/awesome-python).

---

## Overlays

Source code of InvenioRDM instances. These are just a few examples, see the
[InvenioRDM showcase](https://inveniosoftware.org/showcase/) for a more complete list.

* [CaltechDATA](https://github.com/caltechlibrary/caltechdata) - The [CaltechDATA](https://data.caltech.edu) InvenioRDM source code.
* [CaltechAUTHORS](https://github.com/caltechlibrary/caltechauthors) - The [CaltechAUTHORS](https://authors.library.caltech.edu) InvenioRDM source code.
* [CDS](https://github.com/CERNDocumentServer/cds-rdm) - New CERN Institutional Repository CDS, based on InvenioRDM.
* [UltraViolet](https://github.com/nyudlts/ultraviolet) - NYU Libraries' DLTS deployment of the InvenioRDM framework.
* [Zenodo](https://github.com/zenodo/zenodo-rdm) - Zenodo.org source code, powered by InvenioRDM.

## Deployments

Some examples of how to deploy InvenioRDM. For guidance, see the official
[production deployment documentation](https://inveniordm.docs.cern.ch/operate/#production-deployment).

* [Invenio Helm Charts](https://inveniordm.docs.cern.ch/operate/ops/deploy/#kubernetesopenshift-platform-as-a-service-paas) - Official Helm charts for Kubernetes and OpenShift.
* [TU Graz Deployment](https://tu-graz-library.github.io/docs-repository) - Docker compose based deployment.
* [Caltech Authors](https://github.com/caltechlibrary/caltechauthors?tab=readme-ov-file#caltechauthors) Single VM based deployment of v13.


## Extensions

A list of extensions maintained by the community.

### Subjects
* [invenio-subjects-mesh](https://github.com/galterlibrary/invenio-subjects-mesh) - MeSH topical subject terms with qualifiers for InvenioRDM
* [invenio-subjects-mesh-lite](https://github.com/galterlibrary/invenio-subjects-mesh-lite) - MeSH topical subject terms without qualifiers for InvenioRDM
* [invenio-subjects-lcsh](https://github.com/galterlibrary/invenio-subjects-lcsh) - LCSH subject terms for InvenioRDM
* [galter-subjects-utils](https://github.com/galterlibrary/galter-subjects-utils) - Subjects tooling for InvenioRDM.
* [invenio-subjects-nasa](https://github.com/Samk13/invenio-subjects-nasa) - [Nasa thesaurus](https://sti.nasa.gov/nasa-thesaurus/) subject terms for InvenioRDM.
* [invenio-subjects-cessda](https://github.com/Samk13/invenio-subjects-cessda) - [CESSDA](https://www.cessda.eu/) subject terms for Invenio RDM.
* [invenio-vocabularies-extra](https://github.com/ulbmuenster/invenio-vocabularies-extra) - Add some extras to the vocabularies module like jobs, readers and transformers for DDC, bilingual MeSH and GND subjects.

### Workflows
* [invenio-curations](https://github.com/tu-graz-library/invenio-curations) - Enables a curation workflow before publication of records.

### Persistent Identifiers
* [invenio-pidstore-extra](https://github.com/ulbmuenster/invenio-pidstore-extra) - Adds support for URN minting for german and swiss libraries via API of the Deutsche Nationalbibliothek.

### Configuration
* [invenio-config-tuw](https://gitlab.tuwien.ac.at/crdm/invenio-config-tuw) - Customized workflows and baseline configuration for [TU Wien Research Data](https://researchdata.tuwien.ac.at/).
* [invenio-config-tugraz](https://github.com/tu-graz-library/invenio-config-tugraz) - Override configuration from different Invenio modules to meet [TU Graz](https://www.tugraz.at/home) requirements.

### Theming
* [invenio-theme-tuw](https://gitlab.tuwien.ac.at/crdm/invenio-theme-tuw) - Corporate design for [TU Wien](https://www.tuwien.at/), used in [TU Wien Research Data](https://researchdata.tuwien.ac.at/).
* [invenio-theme-tugraz](https://github.com/tu-graz-library/invenio-theme-tugraz) - [TU Graz](https://github.com/tu-graz-library/invenio-theme-tugraz) standard theme for InvenioRDM.
* [invenio-community-themes-tuw](https://gitlab.tuwien.ac.at/crdm/invenio-community-themes-tuw) - Sources for the **themed communities** at TU Wien, showcasing how the feature can be used for more involved customizations.
* [invenio-override](https://github.com/tu-graz-library/invenio-override) - [TU Graz](https://github.com/tu-graz-library/invenio-override) shared institutional theme for multi-institution deployments.

### Analytics/Statistics
* [invenio-analytics-importer](https://github.com/galter-dmt/invenio-analytics-importer) - CLI to retrieve and ingest (Matomo) analytics into your InvenioRDM instance

### General
* [invenio-utilities-tuw](https://gitlab.tuwien.ac.at/crdm/invenio-utilities-tuw) - Extra CLI utilities for InvenioRDM, of varying quality and usefulness.

## For developers

Tools to help you develop, try out and translate InvenioRDM.

* [InvenioRDM Devbox blueprint](https://github.com/ulbmuenster/invenio-devbox) for a new take on developing
* [InvenioRDM Starter](https://starter.front-matter.io/) - A single docker image installation of InvenioRDM
* [Translation tools](https://github.com/oarepo/rdm-lang-tools/) - check for inconsistencies, merge transifex into a single .po file, upload back, check with the help of chatgpt, apply newest translations to an installed RDM.

## Resources

Where to get help and take part. To get involved, see how to
[join the community](https://inveniordm.docs.cern.ch/community/).

### Official Channels

* [Discord Server](https://discord.gg/8qatqBC)
* [Forum](https://invenio-talk.web.cern.ch/)

## Contributing

Your contributions are always welcome! Please take a look at the
[contribution guidelines](https://github.com/inveniosoftware/awesome-invenio/blob/master/CONTRIBUTING.md)
first.

- - -

If you have any question about this opinionated list, do not hesitate to contact me
[@egabancho@fosstodon.org ](https://fosstodon.org/@egabancho) on Mastodont or open
an issue on GitHub.
