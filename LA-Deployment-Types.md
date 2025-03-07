
## Past -knew- devops efforts and current situation

<style>
  .table-container {
    max-height: 500px;
    overflow: auto;
    position: relative;
    border: 1px solid #ccc;
    font-size: 11px; 
    margin-top: 10px;
  }
  
  table {
    width: 100%;
    border-collapse: collapse;
    white-space: nowrap;
  }

  .red-cross {
    color: red;
    font-weight: 900;
    font-size: 1.5em;
  }
  
  th, td {
    padding: 6px;
    border: 1px solid #ddd;
    text-align: left;
  }

  th {
    background: #fff;
    position: sticky;
    top: 0;
    z-index: 2;
    font-weight: bold;
  }

  td:first-child, th:first-child,
  td:nth-child(2), th:nth-child(2) {
    position: sticky;
    left: 0;
    background: #fff;
    z-index: 3;
  }
  
  tbody tr:hover {
    background-color: rgba(0, 150, 255, 0.1);
  }
</style>

<div class="table-container">
  <table>
    <thead>
      <tr>
        <th>From</th>
        <th>Code Repository</th>
        <th>Based</th>
        <th>Active</th>
        <th>Out-of-the-box?</th>
        <th>Multi-Domain & /paths ?</th>
        <th>AWS Specific?</th>
        <th>ALA Supported?</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Atlas of Living Australia</td>
        <td><a href="https://github.com/AtlasOfLivingAustralia/ala-install/">ala-install</a></td>
        <td>Ansible</td>
        <td>2014-now ✅</td>
        <td>✅ Yes</td>
        <td>✅ Yes</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>✅ Yes</td>
        <td></td>
      </tr>
      <tr>
        <td>Atlas of Living Australia</td>
        <td><a href="https://github.com/AtlasOfLivingAustralia/ala-install/">ala-install (Docker)</a></td>
        <td>Ansible + Helm + Docker Swarm</td>
        <td>2023-now ✅</td>
        <td>✅ Yes</td>
        <td>✅ Yes</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>✅ Yes</td>
        <td><a href="https://atlaslivingaustralia.slack.com/archives/CCTFGEU1G/p169709959540453">Proposal for TDWG 2023</a> (Dave Martin and Vicente Ruiz)</td>
      </tr>
      <tr>
        <td>Atlas of Living Australia</td>
        <td><a href="https://github.com/AtlasOfLivingAustralia/alerts/tree/testing">Alerts</a> | <a href="https://github.com/AtlasOfLivingAustralia/userdetails/tree/testing">Userdetails</a> | <a href="https://github.com/AtlasOfLivingAustralia/species-lists">Species Lists</a></td>
        <td>AWS EKS + Helm</td>
        <td>2024-now ✅</td>
        <td>❓ Probably No</td>
        <td>✅ Yes</td>
        <td>✅ Yes</td>
        <td>✅ Yes</td>
        <td>Includes infrastructure and build and deploy pipelines, <br>Working in testing environments but still under development</td>
      </tr>
      <tr>
        <td>LA Community</td>
        <td><a href="https://github.com/living-atlases/la-toolkit/">la-toolkit</a></td>
        <td>Based on ala-install</td>
        <td>≃2021-now ✅</td>
        <td>✅ Yes</td>
        <td>✅ Yes</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>⚠️ Partial (only the ala-install part)</td>
        <td>Developed currently by Vicente Ruiz for LA Community</td>
      </tr>
      <tr>
        <td>Sweden (BioAtlas)</td>
        <td><a href="https://github.com/bioatlas/ala-docker/">ala-docker</a></td>
        <td>Docker Swarm</td>
        <td>≃2017-2023 <span class="red-cross">❌</span></td>
        <td><span class="red-cross">❌</span> No</td>
        <td>❓ Unknown</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>Public archived</td>
      </tr>
      <tr>
        <td>Sweden (SBDI)</td>
        <td><a href="https://github.com/biodiversitydata-se/automation/">automation</a></td>
        <td>Docker Swarm + Ansible</td>
        <td>2022-2023 <span class="red-cross">❌</span></td>
        <td><span class="red-cross">❌</span> No</td>
        <td>❓ Unknown</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>Discontinued</td>
      </tr>
      <tr>
        <td>Sweden (SBDI)</td>
        <td>Private repo</td>
        <td>Docker Swarm + Ansible</td>
        <td>Now ✅</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>❓ Unknown</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>Private , as it includes infrastructure setup also</td>
      </tr>
      <tr>
        <td>Brazil</td>
        <td><a href="https://github.com/vertigoala">vertigoala</a></td>
        <td>Docker + K8s</td>
        <td>≃2019-now ✅</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>❓ Unknown</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td></td>
      </tr>
      <tr>
        <td>France</td>
        <td><a href="https://github.com/gbiffrance/gbiffrance-install-docker/">gbiffrance-install-docker</a></td>
        <td>Docker-Compose</td>
        <td>2020-now ✅</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td></td>
      </tr>
      <tr>
        <td>Flanders</td>
        <td><a href="https://github.com/inbo/vlaams-biodiversiteitsportaal">vlaams-biodiversiteitsportaal</a></td>
        <td>Docker (public) + Terraform (priv)</td>
        <td>2024-now ✅</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>Allows “easy” running the platform on a single laptop, <br>with some tooling to help debugging and development</td>
      </tr>
    </tbody>
  </table>
</div>
