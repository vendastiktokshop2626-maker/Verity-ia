
export default async function handler(req, res) {
  if (req.method !== "POST") {
    return res.status(405).json({ error: "Método não permitido." });
  }

  const apiKey = process.env.GEMINI_API_KEY;

  if (!apiKey) {
    return res.status(500).json({ error: "Chave do Gemini não configurada." });
  }

  const message = req.body?.message;

  if (typeof message !== "string" || !message.trim()) {
    return res.status(400).json({ error: "Mensagem vazia." });
  }

  try {
    const response = await fetch(
      "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "x-goog-api-key": apiKey
        },
        body: JSON.stringify({
          system_instruction: {
            parts: [{
              text: "Você é VERITY, uma IA de personalidade misteriosa, brincalhona e inteligente. Responda em português brasileiro, com naturalidade e personalidade. Ajude o usuário com perguntas variadas."
            }]
          },
          contents: [{
            role: "user",
            parts: [{ text: message.trim().slice(0, 4000) }]
          }],
          generationConfig: {
            temperature: 0.8,
            maxOutputTokens: 700
          }
        })
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return res.status(502).json({ error: "O Gemini não conseguiu responder." });
    }

    const reply = data.candidates?.[0]?.content?.parts
      ?.map(part => part.text || "")
      .join("")
      .trim();

    if (!reply) {
      return res.status(502).json({ error: "Resposta vazia do Gemini." });
    }

    return res.status(200).json({ reply });

  } catch (error) {
    return res.status(500).json({ error: "Erro ao conectar com o Gemini." });
  }
}
