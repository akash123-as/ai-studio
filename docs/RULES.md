# Agent rules

1. Every agent has its own workspace folder and its own Blender file. It only writes there.
2. An agent never edits another agent's files.
3. To get something from another agent, post a request file in the project's requests folder (F:\AI\studio-data\projects\<project-id>\requests\). The format is in requests/FORMAT.md.
4. The owner agent puts a versioned COPY of the item into the requester's incoming folder.
5. Original source files are read-only. Shared results have a name, version, date and source.
6. Conflicts go to the orchestrator. They are never silently overwritten.
7. Only the assembler agent edits the master scene.
8. Heavy GPU jobs run one at a time.
9. Local models by default. Nothing goes online without the owner's explicit permission. The one standing exception: agents may search the sources in docs/ASSET_SOURCES.md, sending only search words and asset IDs.
10. Every asset records its source and licence.
11. Online assets and music must follow docs/ASSET_SOURCES.md. Every download needs the owner's approval.
