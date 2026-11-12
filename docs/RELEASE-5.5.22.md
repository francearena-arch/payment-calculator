# Release 5.5.22

Remove the Nexi logo from every page of generated PDFs, including the document sent as an email attachment. PDF generation no longer fetches or embeds the logo image. Keep the existing comparison title, non-binding notice, page numbering and calculation content. The application header logo remains unchanged.

Validation: generated DE/FR/EN/IT PDFs inspected for zero embedded images, retained comparison notices and titles, and correct pagination. Existing automated tests passed. Production build validated by hosting checks.
