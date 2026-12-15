# Contributor and mailing-list request form

The form is disabled until an approved form processor is configured. It does not automatically add recipients to a mailing list, send marketing, or grant repository access.

## Activation checklist

1. Authorize the hosted form processor before routing visitor data to it. If using Formspree, create one VSS-IT form and verify **tclarin@visualsec.solutions** as the form's target email. Keep notifications to the company inbox only and review the provider's retention and spam settings.
2. Add the verified HTTPS endpoint of the form (`https://formspree.io/f/FORM_ID`) as `data-endpoint` in `participate/index.html`. The public endpoint is not an API secret. Do not put mailbox credentials, API tokens, or exported submissions in the repository.
3. Before linking publicly, test contributor, mailing-list and joint requests using synthetic data only. Verify receipt in the company inbox, including display of the recipient intent and opt-in, and confirm a rejected request never shows a success message. Ensure the approved privacy notice identifies the processor.
4. Review contributor requests before sending GitHub invites. Confirm mailing-list consent and email ownership before sending updates; retain consent and provide an unsubscribe route.
