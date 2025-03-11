
<div class="table-container">
  <table>
    <thead>
      <tr>
        <th>From</th>
        <th>Code Repository</th>
        <th>Based</th>
        <th>Active</th>
        <th>Out-of-the-box?</th>
        <th>SubDomains & /paths ?</th>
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
        <td><a href="https://atlaslivingaustralia.slack.com/archives/CCTFGEU1G/p169709959540453">POC presented in TDWG 2023</a></td>
      </tr>
      <tr>
        <td>Atlas of Living Australia</td>
        <td><a href="https://github.com/AtlasOfLivingAustralia/alerts/tree/testing">Alerts</a> | <a href="https://github.com/AtlasOfLivingAustralia/userdetails/tree/testing">Userdetails</a> | <a href="https://github.com/AtlasOfLivingAustralia/species-lists">Species Lists</a></td>
        <td>AWS Cloudformation +<br>AWS EKS + Helm</td>
        <td>2024-now ✅</td>
        <td>No</td>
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
        <td>⚠️ Partial<br>(only the ala-install part)</td>
        <td>Developed by Vicente Ruiz for LA Community</td>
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
        <td>Private, as it includes infrastructure setup also</td>
      </tr>
      <tr>
        <td>Brazil</td>
        <td><a href="https://github.com/vertigoala">vertigoala</a></td>
        <td>Docker + K8s + helm + <br>CI/CD with private gitlab</td>
        <td>≃2019-now ✅</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>❓ Unknown</td>
        <td><span class="red-cross">❌</span> No</td>
        <td><span class="red-cross">❌</span> No</td>
        <td>Current repository is private gitlab<br>and we use rancher for environment management</td>
      </tr>
      <tr>
        <td>France</td>
        <td><a href="https://github.com/gbiffrance/gbiffrance-install-docker/">gbiffrance-install-docker</a></td>
        <td>Docker-Compose</td>
        <td>2020-2021<br>Last commit 4y ago</td>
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
