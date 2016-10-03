### Evaluation order

The order evaluation of attributes in ZPT-Java is not equal than ZPT's. The new order is:

*   `tal:repeat`
*   `tal:on-error` / `i18n:on-error`
*   `tal:define`
*   `i18n:domain`
*   `i18n:define`
*   `tal:condition`
*   `tal:content` / `i18n:content`
*   `tal:attributes` / `i18n:attributes`
*   `tal:omit-tag`
*   `tal:tag`
*   content