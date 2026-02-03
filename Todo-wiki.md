
# TODO – Responsable Infrastructure / Suivi (Monitoring Zabbix)

## Tâches principales

* [ ] Vérifier que chaque nouvelle machine créée sur **Proxmox** est automatiquement ou manuellement ajoutée dans **Zabbix**

  * [ ] Vérifier la configuration du Zabbix Agent sur la machine
  * [ ] Vérifier l’état *Up* dans le Dashboard Zabbix
  * [ ] Associer le bon template Zabbix (Linux / Windows / Réseau)

* [ ] Exporter un **rapport hebdomadaire des performances**

  * [ ] CPU et RAM
  * [ ] Occupation des disques
  * [ ] Disponibilité des services critiques
  * [ ] Liste des alertes déclenchées
  * [ ] Ajouter le rapport au **dossier final du projet**

---

## Rappels de suivi

* [ ] Vérifier quotidiennement le tableau de bord Zabbix
* [ ] Contrôler les triggers en état *High* ou *Disaster*
* [ ] Mettre à jour la documentation de monitoring si modification
