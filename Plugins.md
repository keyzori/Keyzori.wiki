# Route modules and extensions

V3 ships its [route modules](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/src/plugins/) with the server. The older dynamic plugin and Stripe plugin instructions do not apply to this version. Do not look for a runtime plugin list or a plugin migration step.

To integrate with another system, keep that logic in your own service. Use [events](Events-and-Webhooks) to read authorised changes or use the server's signed webhooks to receive them. To change the server itself, edit the relevant route module and follow the [contribution guide](https://github.com/keyzori/Keyzori/blob/1c67e3e4e382a66db643bbe9acc58c2fc802dd0c/CONTRIBUTING.md).
