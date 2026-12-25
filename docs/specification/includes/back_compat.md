Implementations SHOULD ensure backward compatibility. To achieve backward compatibility, the implementation MUST be able to read all messages from the previous releases of the protocol with the same MAJOR version. The implementation MAY also be able to read messages from previous releases of the protocol with a different MAJOR version.

!!! note

    Implementing only the latest version of the protocol may not be enough to read streams written in earlier versions. A new MINOR version may store the data differently. For example, Jelly-RDF 1.2 uses a different frame layout than Jelly-RDF 1.0 and 1.1, so a consumer has to support both layouts to read all 1.x streams.