# Synthetic business requirements
Use `id@version` as the import identity; keep it in a Jira custom/external reference or Confluence metadata so changing the title does not duplicate the requirement. Record the remote ID and content hash after any later authorized import. Anchors are proposed source links to validate, not proof a connector synchronized them or a graph traversal found them. This fixture contains no live ticket references and does not write to a connector.

Use the same requirement IDs and checked version in A (Git tests) and B (native Test Catalog only). Record B's native test IDs from the actual import. The r11/r12 anchors name Git comparator assets; do not feed their repo content to B.
